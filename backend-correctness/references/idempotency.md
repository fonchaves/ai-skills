# Idempotency

An operation is idempotent when doing it twice leaves the same result as doing it once.
Providers deliver webhooks at least once, clients retry on timeouts, and users click twice, so
any handler that charges, credits, creates or sends will run more than once. It shows up as a
customer emailed twice, credits added twice, two subscriptions, two charges.

## Incoming webhooks

1. **Verify the signature on the raw body, before anything else.** Signatures are computed over
   the exact bytes; a parsed and re-serialized JSON body fails verification or, worse, tempts
   skipping it. In a Next.js route handler read `await req.text()` and pass that to the provider's
   verifier. An unverified webhook is an open endpoint that grants whatever it handles.
2. **Insert the event ID first.** A `processed_events` table unique on `(provider, event_id)`
   (or one table per provider): IDs from two providers can collide, and one would swallow the
   other. Insert with `ON CONFLICT DO NOTHING RETURNING`, in one transaction with the business
   writes, so a crash between them doesn't mark an event done that wasn't. No row back: if the
   handler's effects are database-only, the event is done; answer 2xx and stop. If it has external
   effects, read the operation's state: `done` answers 2xx and stops, `pending` is resumed by the
   retry path in "Side effects outside the database", never dropped. Answer 2xx either way: the
   durable `pending` row owns the retry.
3. **Don't rely on arrival order.** `subscription.updated` can arrive before `created`. When the
   handler needs current state, fetch the object from the provider's API instead of applying the
   event's snapshot on top of local state.
4. **Answer 2xx fast.** Providers time out and redeliver slow handlers. If the project already has
   a job queue, move the heavy work to a job, but record the event and the job (or an outbox row)
   in the same transaction, and dispatch after commit from that row; with a Postgres-backed queue
   the job insert itself joins the transaction. **A webhook lost after a 2xx**: the event marker
   committed, the handler answered and crashed before enqueueing, and the redelivery was discarded
   as a duplicate. Don't add a queue only for this.
5. **Answer 2xx to duplicates and events you ignore.** A 4xx or 5xx makes the provider retry, and
   some disable an endpoint after repeated failures.

## Outgoing calls that charge or create

Send an idempotency key with every call that charges, refunds, creates a subscription or sends a
paid message, if the provider supports one (Stripe's `Idempotency-Key`, most payment gateways).
Generate the key once per business operation (a random UUID stored on the order or payment row)
and reuse it on every retry of that operation. A key generated per HTTP attempt protects nothing.

## Own endpoints that create orders or payments

Require an `Idempotency-Key` header and reject a request without one with 400, so a timeout and
retry can't charge twice. Don't generate a missing key on the server: a key made per request
differs on every retry and deduplicates nothing. Claim the key before the side effect: insert
(user, operation, key) as `pending` with a hash of the request body, unique on those three, with
`ON CONFLICT DO NOTHING RETURNING`. Looking the key up after the operation lets two concurrent first
requests both miss and both charge. The winner runs the operation and stores the response as `done`.
A request whose insert conflicts reads the row: `done` with the same body hash returns the stored
response, `pending` answers 409 (retry later) without running again, and a different body hash is a
422. A `pending` left by a crash follows the retry path in "Side effects outside the database".

## Keys

**Never use personal data as a key** (email, tax ID, phone): it lands in logs and tables that
outlive the account, and two legitimate operations by one person collide. Use provider event IDs,
random UUIDs, or IDs of your own records.

## Side effects outside the database

A marker only protects what commits with it. **A marker committed before an external call** (a
provider charge, an email, creating a GitHub issue) loses the effect when the process dies in
between: every retry sees the marker and skips.

- **Effects in the database**: the marker and the business writes in one transaction.
- **External effects**: record the operation with a state, `pending` in the same transaction as the
  business writes, then `done` with the external result (the charge ID, the issue URL). Skip only
  when `done`. A `pending` row older than a timeout is retried by the next delivery or a sweeper,
  and the call carries the provider's idempotency key, so a retry after a crash doesn't duplicate.
  Both may find the same stale row, so a retry first takes an atomic lease: `UPDATE ... SET
  lease_until = now() + interval '5 minutes', attempt = attempt + 1 WHERE id = $1 AND state =
  'pending' AND lease_until < now() RETURNING attempt`; zero rows means another holds it. Only the
  holder calls, and it marks `done` only `WHERE attempt = <its attempt>`, so a late holder can't
  overwrite.
  Writing the intent in the transaction and sending it afterwards is the transactional outbox
  pattern.
- **A provider with no idempotency key** forces a choice, made explicitly per effect: claim then
  call is at-most-once (a crash loses the effect), call then record is at-least-once (a crash may
  duplicate it). Add a way to detect the rare miss: for the GitHub-issue case, a `pending` claim
  older than a few minutes falls back to searching for the issue before creating it again.

A retried job or a cron that runs twice is a redelivered webhook, with the same fix. A "did I
already do this?" search against an index that lags (a search API, a replica) is not a marker on
its own; see [race-conditions.md](race-conditions.md).

## Test

- When the same event arrives twice in a row, then the effect happens once and both answers are 2xx.
- When the same event arrives twice at once (`Promise.all`), then the effect happens once.
- When the signature is wrong or the body was altered, then nothing changes and the answer is 4xx.
- When events arrive out of order, then the final state matches the provider's.

Fake only the provider (its signature with a test secret, its API responses); the handler, the
database and the `processed_events` table are real.
