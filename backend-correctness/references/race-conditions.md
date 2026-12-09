# Race conditions

A race happens wherever code reads a value, decides on it, then writes: two requests read the
same state before either writes, and both act. Look for it around stock, credits, balances,
coupons, quotas, seats, invitations, counters, "create if it doesn't exist" and "only the first
one wins". It shows up as negative stock, a coupon used twice, duplicate orders, a balance below
zero.

## Fix in the database, in this order

Pick the first that can express the rule. Each makes the database refuse the second writer, so
the guarantee holds across requests, processes and copies of the app.

1. **Unique constraint.** "At most one X per Y" (one redemption per user and coupon, one
   subscription per account, one processed event per `(provider, event_id)`) is a unique index.
   Insert with `ON CONFLICT (<key columns>) DO NOTHING RETURNING`
   (`.onConflictDoNothing({ target: [...] }).returning()` in Drizzle); an untargeted one also
   swallows another unique index's violation. An empty `RETURNING` means "already done" only when the effect is database-only and
   commits with the insert; with an external effect, read the row's state (see "The operation
   record" in [idempotency.md](idempotency.md)).
2. **Atomic conditional update.** "Take one if any are left" is one statement:
   `UPDATE coupons SET uses = uses + 1 WHERE id = $1 AND uses < max_uses RETURNING id`. Zero rows
   affected means the limit was reached; answer with the business error, don't retry blindly. A
   `CHECK (balance >= 0)` constraint backs it up.
3. **Transaction with a row lock.** When the decision needs several reads or tables, lock the row
   first: `SELECT ... FOR UPDATE` (`.for('update')` in Drizzle) inside a transaction, then decide
   and write before committing. Lock rows in a fixed order (by ID) when a transaction locks more
   than one, or two transactions deadlock.

**A transaction alone doesn't fix it**: Postgres's default isolation (read committed) lets two
transactions read the same row and both write. Only the constraint, the condition in the `UPDATE`
or the lock serializes them.

## What doesn't work

- **Redis or in-memory locks**: an in-memory lock covers one process, and the app may run as
  several. A distributed lock can expire while its holder is paused (GC, slow I/O), and then two
  holders write; Kleppmann's analysis of distributed locking shows only the store you write to can
  refuse the stale writer (a fencing token). Here that store is the database, so let it enforce.
- **Reading the value from a cache**: the cache is older than the database, which widens the race.
- **A queue to serialize writes**: new infrastructure, and a retried job races with itself.
- **Disabling the button**: a second tab, a retry or a script still sends two requests.
- **Check-then-act against an eventually consistent read**: a "dedup" step that searches an index
  (a search API, a replica, a cache) before acting still duplicates, because the index lags the
  write. Real case: a webhook handler searched GitHub issues for the note's ID before creating the
  issue; a redelivery seconds later didn't find the first issue yet and created a second. Fix: an
  atomic claim with a state and a lease, so a crash between the claim and the call isn't lost; see
  "The operation record" in [idempotency.md](idempotency.md). The claim is a database unique key;
  an exclusive file create (`open(path, "x")`) claims only on one host, so it fits a local script,
  never several copies.

## Several copies of a process

Assume the web and any worker may each run as several copies. State that must hold across requests
lives in the database, never in a module-level variable.

- **Migrations** run in one place, the migrator, before any copy serves, under the blocking
  advisory lock (`pg_advisory_lock`) if the migrator doesn't take one itself. No copy serves until
  they finished. `ON CONFLICT` is never the answer for schema changes.
- **Data written at start-up** (seed rows, config rows) is itself idempotent: `ON CONFLICT
  (<key>) DO NOTHING` or `DO UPDATE`, or an existence check inside the lock. A lock alone only
  serializes the copies, and the second one writes again.
- **A copy serves before required work finished**: it took `pg_try_advisory_lock`, failed and
  skipped. Try-lock-and-skip is only for optional or idempotent background work.

If the end-to-end setup can start two copies of the web (an env var such as `E2E_WEB_COPIES=2`),
run it after touching shared state.

## Existing data

**A new unique constraint fails to apply**: duplicates already exist. Don't delete them. Report
how many, with a query that lists them, and propose a cleanup (which row to keep and why) for the
owner to approve, as its own migration before the constraint.

## Test

Each fix has a test that fires two requests at the same time against the real route and a real
test database, and asserts one effect:

```ts
it("when two requests redeem the last use of a coupon at once, then only one succeeds", async () => {
  const [a, b] = await Promise.all([redeem(user, coupon), redeem(user2, coupon)]);
  expect([a.status, b.status].sort()).toEqual([200, 409]);
  expect(await countRedemptions(coupon)).toBe(1);
});
```

**A race test that passes against broken code**: both requests shared one database connection (a
pool of size 1, or one transaction wrapping the test), which serializes them. Give the pool at
least two connections. Make the test fail against the unfixed code first when you can: a race test
that never failed may not be racing.
