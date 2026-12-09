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
2. **Insert the event ID first.** A `processed_events` table with the provider's event ID as a
   unique key (plus provider and received time). Insert with `ON CONFLICT DO NOTHING RETURNING`;
   no row back means it was already handled: answer 2xx and stop. Do the insert and the business
   writes in one transaction, so a crash between them doesn't mark an event done that wasn't.
3. **Don't rely on arrival order.** `subscription.updated` can arrive before `created`. When the
   handler needs current state, fetch the object from the provider's API instead of applying the
   event's snapshot on top of local state.
4. **Answer 2xx fast.** Providers time out and redeliver slow handlers. If the project already has
   a job queue, record the event and enqueue the heavy work; don't add a queue only for this.
5. **Answer 2xx to duplicates and events you ignore.** A 4xx or 5xx makes the provider retry, and
   some disable an endpoint after repeated failures.

## Outgoing calls that charge or create

Send an idempotency key with every call that charges, refunds, creates a subscription or sends a
paid message, if the provider supports one (Stripe's `Idempotency-Key`, most payment gateways).
Generate the key once per business operation (a random UUID stored on the order or payment row)
and reuse it on every retry of that operation. A key generated per HTTP attempt protects nothing.

## Own endpoints that create orders or payments

Accept an `Idempotency-Key` header. Store the key, scoped to the user, with a unique constraint and
the response it produced; a repeated key returns the stored response without running again. A
repeated key with a different body is a 422, not a second operation.

## Keys

**Never use personal data as a key** (email, tax ID, phone): it lands in logs and tables that
outlive the account, and two legitimate operations by one person collide. Use provider event IDs,
random UUIDs, or IDs of your own records.

## Jobs and scripts

A retried job or a cron that runs twice is a redelivered webhook. Same fix: an atomic marker (a
unique row, an exclusive file create) written before or with the side effect. A "did I already do
this?" search against an index that lags (a search API, a replica) is not a marker; see
[race-conditions.md](race-conditions.md).

## Test

- When the same event arrives twice in a row, then the effect happens once and both answers are 2xx.
- When the same event arrives twice at once (`Promise.all`), then the effect happens once.
- When the signature is wrong or the body was altered, then nothing changes and the answer is 4xx.
- When events arrive out of order, then the final state matches the provider's.

Fake only the provider (its signature with a test secret, its API responses); the handler, the
database and the `processed_events` table are real.
