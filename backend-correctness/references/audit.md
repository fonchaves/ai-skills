# Read-only audit

Read code and run read-only commands only: no file edits, no migrations, no installs, no commits,
and no writes to the project's real databases (development, beta, production). An audit that
changes things can't be trusted as a picture of the project, and a migration run against the wrong
database can't be undone. The existing test suite may run only against an isolated test database
(its own database or container); if you can't tell which database it uses, don't run it, and say
so.

## What to check

**Integration tests**
- Framework, test command, whether a separate test database exists, how tests connect to it.
- Current pass/fail counts (if runnable); skipped tests and why.
- Which flows hit real routes with a real database, and which only have mocked unit tests.
- Missing coverage for repetition, limits and access by another user on money and data flows.

**Client trust**
- Prices, totals, discounts, roles, limits computed or accepted from the client.
- Request bodies spread into inserts or updates (mass assignment); IDs used without an ownership
  check.
- Browser-prefixed env vars, each classed public or secret; secrets in client code or git history
  (list for rotation).
- Tables without row-level security; each policy in plain language; permissive policies; the
  connection role user queries run as; places that use the owner or a `BYPASSRLS` connection;
  whether policies read the user from a setting that a client reaching the database directly
  could set.
- `SECURITY DEFINER` functions: what each does, whether `EXECUTE` is revoked from `PUBLIC` and
  granted only to the app role, whether `search_path` is pinned with `pg_temp` last, and whether
  the app role can create in a schema on it (`has_schema_privilege('<app role>', 'public',
  'CREATE')`).

**Race conditions**
- Every read-decide-write on a limited resource, and whether a unique constraint, a conditional
  update checking affected rows, or a row lock protects it.
- State kept in process memory; start-up work that two copies would run at once; copies that
  serve before migrations finish.
- Dedup by searching or reading a lagging index before acting.

**Idempotency**
- Webhook signature verification on the raw body; a processed-events table unique on
  `(provider, event_id)`; handling of out-of-order events; slow handlers.
- External effects recorded `pending` then `done` with a lease, not marked done before the call;
  webhooks that answer 2xx on a `pending` event with no sweeper or job to retry it.
- Idempotency keys on outgoing charge or create calls, and whether they're reused on retry.
- Own endpoints that create orders or payments require an `Idempotency-Key` and claim it before the
  side effect; personal data used as a key.

**Separation of responsibilities**
- The longest files, and which mix UI, business rules and data or external-service access.
- Business rules duplicated between client and server.

## Output

Findings go where the owner works, not into a file committed to the repository: by default a report
in the chat; when asked, GitHub issues (one per finding, or one per concept for many small ones,
with no label, so the owner chooses which to queue).

1. **Top five risks** first, highest first, each in one line with its file and line.
2. **One table per concept**:

   | Finding | Risk | Where | Suggested fix |
   |---|---|---|---|
   | Coupon use count read then written in two queries | high | `src/server/coupons.ts:42` | `UPDATE ... WHERE uses < max_uses`, check rows affected; add a concurrent test |

   Risk: **high** loses money, leaks or corrupts another user's data, or exposes a secret;
   **medium** duplicates work or data, or breaks under retries or several copies; **low** makes
   future bugs likely (missing tests, mixed files).
3. **Not verified**: anything you couldn't check, each with the reason ("not verified: the
   production policies live in the hosting dashboard, not in migrations"). Never guess a status: an
   assumed "protected" hides the finding that matters.
4. **What to fix first, and why**: usually integration tests for the flow at risk first (they make
   every later fix provable), then client trust, then races and idempotency on money, and refactors
   last, behind the tests.
