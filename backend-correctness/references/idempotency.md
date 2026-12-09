# Idempotency

An operation is idempotent when doing it twice leaves the same result as doing it once.
Providers deliver webhooks at least once, clients retry on timeouts, and users click twice, so
any handler that charges, credits, creates or sends will run more than once. It shows up as a
customer emailed twice, credits added twice, two subscriptions, two charges.

## The operation record

Every repeatable operation is claimed with a row unique on its key (`(provider, event_id)` for a
webhook, `(user, operation, key)` for an endpoint), inserted with `ON CONFLICT (<key columns>) DO
NOTHING RETURNING` (Drizzle: `.onConflictDoNothing({ target: [...] }).returning()`). Name the
target: an untargeted one also swallows another unique index's violation, which then reads as a
duplicate. Looking the key up first and inserting after lets two concurrent first requests both
miss. What the claim protects depends on where the effect lands.

- **Effects in the database**: the claim and the business writes commit in one transaction. A
  conflict then means done, since the claim can't exist without the writes.
- **External effects** (a provider charge, an email, creating a GitHub issue): a claim committed
  before the call loses the effect if the process dies in between, because every retry sees the
  claim and skips. So the row carries a state and a lease: the claiming insert writes `state =
  'pending'`, `lease_until = now() + <lease>` (longer than the slowest call), `attempt = 1` and what
  the call needs (payload, the provider's idempotency key), together with the local writes. The
  holder calls, then completes with `UPDATE ... SET state = 'done', result = ... WHERE <key> AND
  state = 'pending' AND attempt = <its attempt>`; local writes that depend on the result commit in
  that transaction only if it affected one row. Zero rows means the holder lost its lease: it
  writes nothing, and the provider's idempotency key turns its call into a repeat, not a second
  effect. A holder whose call fails releases its lease, fenced like the completion: `UPDATE ... SET
  lease_until = NULL WHERE <key> AND state = 'pending' AND attempt = <its attempt>`, so a late
  holder can't drop a newer holder's live lease. Release at once only when a retry can't duplicate:
  the provider takes the idempotency key, or the request never reached it. An ambiguous failure
  (timeout, reset after sending) without a provider key keeps the lease until it expires, and the
  choice below applies.
- **A conflict on an external operation** reads the row. `done`: return the stored result.
  `pending` with a live lease: someone holds it, so don't call. `pending` with an expired lease (the
  holder crashed): take it over with `UPDATE ... SET lease_until = now() + <lease>, attempt =
  attempt + 1 WHERE <key> AND state = 'pending' AND (lease_until IS NULL OR lease_until < now())
  RETURNING attempt`; zero rows means another retrier won. A takeover resumes only the external
  call, from what the row persisted; the local writes committed with the claim never run again.
- **Someone must retry an expired `pending`**: a sweeper (or a job queue) that takes stale rows
  over with the same `UPDATE`, or the caller's own retry. Without a sweeper, any answer but `done`
  must make the caller retry (see the webhook and endpoint sections).

Writing the intent in the transaction and sending it afterwards is the transactional outbox pattern.

**A provider with no idempotency key** makes the takeover a choice, made explicitly per effect: a
holder may have crashed after the call, so taking over is at-least-once (may duplicate), and
leaving expired `pending` rows for a person is at-most-once (may lose). Add a way to detect the rare
case: for a GitHub issue, the new holder searches for the issue before creating it again.

A retried job or a cron that runs twice is a redelivered webhook, with the same fix. A "did I
already do this?" search against an index that lags (a search API, a replica) is not a claim; see
[race-conditions.md](race-conditions.md).

## Incoming webhooks

1. **Verify the signature on the raw body, before anything else.** Signatures are computed over
   the exact bytes; a parsed and re-serialized JSON body fails verification or, worse, tempts
   skipping it. In a Next.js route handler read `await req.text()` and pass that to the provider's
   verifier. An unverified webhook is an open endpoint that grants whatever it handles.
2. **Claim the event first**, in a `processed_events` table unique on `(provider, event_id)` (or one
   table per provider): IDs from two providers can collide, and one would swallow the other. A
   conflict follows the operation record above. Answer 2xx only when the event is `done`, or when a
   sweeper or job retries expired `pending` rows (the durable row then owns the retry). Without one,
   a held `pending`, a lost takeover or a failed call answers 503, so the provider redelivers after
   the lease expires: a 2xx tells it to stop, and a crashed holder's event is lost.
3. **Don't rely on arrival order.** `subscription.updated` can arrive before `created`. When the
   handler needs current state, fetch the object from the provider's API instead of applying the
   event's snapshot on top of local state.
4. **Answer fast.** Providers time out and redeliver slow handlers. If the project already has a job
   queue, move the heavy work to a job, recording the event and the job (or an outbox row) in the
   same transaction and dispatching after commit from that row; with a Postgres-backed queue the job
   insert itself joins the transaction and is durable from the commit. With an external queue, no
   job exists until the outbox relay (the process that enqueues undispatched rows) sends it, so the
   relay owns the retry until then. Either way 2xx after commit is safe. **A webhook lost after a
   2xx**: the event claim committed, the handler answered and crashed before enqueueing, and the
   redelivery was discarded as a duplicate. Don't add a queue only for this.
5. **Answer 2xx to duplicates of a `done` event and to events you ignore.** A non-2xx makes the
   provider retry or give up, and some disable an endpoint after repeated failures.

## Outgoing calls that charge or create

Send an idempotency key with every call that charges, refunds, creates a subscription or sends a
paid message, if the provider supports one (Stripe's `Idempotency-Key`, most payment gateways).
Generate the key once per business operation (a random UUID stored on the operation record) and
reuse it on every retry of that operation. A key generated per HTTP attempt protects nothing.

## Own endpoints that create orders or payments

Require an `Idempotency-Key` header and reject a request without one with 400, so a timeout and
retry can't charge twice. Don't generate a missing key on the server: a key made per request
differs on every retry and deduplicates nothing. Claim `(user, operation, key)` with a hash of the
request body, as the operation record above. A conflict with a different body hash is a 422.
Otherwise: `done` returns the stored response; `pending` with a live lease answers 409 (retry
later); `pending` with an expired lease is taken over by this request, which resumes the external
call, or a key whose first request crashed would answer 409 forever. A takeover that returns zero
rows re-reads the row: `done` returns the stored response, anything else 409.

## Keys

**Never use personal data as a key** (email, tax ID, phone): it lands in logs and tables that
outlive the account, and two legitimate operations by one person collide. Use provider event IDs,
random UUIDs, or IDs of your own records.

## Test

- When the same event arrives twice in a row, then the effect happens once and both answers are 2xx.
- When the same event arrives twice at once (`Promise.all`), then the effect happens once.
- When the signature is wrong or the body was altered, then nothing changes and the answer is 4xx.
- When events arrive out of order, then the final state matches the provider's.
- When two requests with the same `Idempotency-Key` arrive at once, then one operation runs and the
  other gets 409 or the same response.
- When the same key arrives with a different body, then the answer is 422.
- When a pending operation's lease expired, then exactly one retry runs it.
- When a delivery finds its event `pending` and no sweeper runs, then it answers 503.

Fake only the provider (its signature with a test secret, its API responses); the handler, the
database and the `processed_events` table are real.
