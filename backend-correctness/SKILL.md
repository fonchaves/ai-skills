---
name: backend-correctness
description: Rules and checklists that keep server code correct under concurrency, retries and hostile clients - race conditions on limited resources, idempotent webhooks and payment calls, server-side authority over prices, permissions and secrets, row-level security, behaviour-preserving refactors of large mixed files, and integration tests that hit real routes and a real test database. Use when writing, changing or reviewing server code that touches a limited resource (credits, balances, stock, quotas, coupons, seats, invitations), payments or webhooks (Stripe, a payment gateway, any provider callback), permissions, authorization or row-level security, values that come from the client, secrets or env vars exposed to the browser, when refactoring a large file that mixes UI, business rules and data access, or writing integration tests for such flows - for example "add a coupon redemption endpoint", "handle the Stripe webhook", "refactor this 900-line page". Also use on requests to audit a project's backend for correctness or safety ("audit the backend", "is this race-safe?") and to set up a new project's server and data layer. Not for UI styling, copy, docs-only changes or front-end work that sends nothing new to the server.
---

# Backend correctness

Code that passes a demo still breaks in production in five predictable ways: two requests race for
the same resource, a retried webhook or payment runs twice, the server trusts a value the browser
sent, a large file can't be changed without side effects, and tests mock away the thing they claim
to check. This skill is the guard for each. The examples assume Postgres with Drizzle, Next.js,
Bun or Node, and Vitest or `bun test`; where the project uses another stack, apply the same rule
with its tools.

Source: adapted from Mano Deyvin, "Fundamentos de Engenharia de Software para Vibe Coders"
(manodeyvin.com.br/p/fundamentos-de-engenharia-de-software).

## Rules for every run

- **The database enforces invariants, not the application.** Every read-decide-write on a limited
  resource (check balance, then debit) races when two requests interleave. Enforce it where the
  write lands: a unique constraint, a conditional `UPDATE ... WHERE` that checks affected rows, or a
  row lock. Redis locks, in-memory locks, queues and cache reads don't protect a write they don't
  own, and a disabled button is only UX.
- **Every side effect that can be retried is idempotent.** Providers redeliver webhooks, clients
  retry on timeouts, users double-click. Claim each operation with a row unique on its key (event
  ID, idempotency key): a database effect commits in one transaction with the claim; an external
  effect (a provider call, an email) is claimed `pending` under a lease, called with the provider's
  idempotency key when it has one, then marked `done`. Never rely on a "did I already do this?"
  read, and never mark done before the effect happened.
- **The server decides.** Anything in the browser can be read and changed. Recompute prices,
  discounts, totals, permissions and plan limits on the server, and ignore those fields from the
  request body. Secrets never reach the browser bundle.
- **Ownership is checked twice.** Filter every query by the current user in code, and keep
  row-level security (or the stack's equivalent) as a second barrier. One alone fails silently: a
  missing filter leaks data, and an owner or `BYPASSRLS` connection skips the policies.
- **Every fix carries the test that proves it.** A race fix ships with a test that fires two
  requests at once (`Promise.all`) and shows one effect; an idempotency fix with the same event
  twice, sequentially and concurrently. Without the test, the next refactor reopens the hole.
- **Tests stay honest.** Never delete, skip or weaken a test (removed assertions, loosened
  expectations, `.skip`/`.only`, a mock of the database or of the rule under test) to make checks
  pass: a green run bought this way hides the very bug the test was written for. A test that fails
  on a real bug the change needs fixed gets the code fixed. A bug outside the change leaves with
  its reproducing test in a follow-up issue rather than as a red test in an unrelated change, which
  merge gates would block. An existing test failing for a pre-existing bug is never skipped: stop
  and ask the owner.
- **Never destroy data or protections to make something work.** Existing duplicates that block a
  new constraint are reported with a cleanup proposal, not deleted. A policy, constraint or check
  is never disabled to get past an error; the error is the finding.
- **Change one thing at a time.** Policy and constraint changes go in their own migration; a
  refactor moves code without changing behaviour. Mixed changes can't be reviewed or reverted.

## Modes

### Implementing a change

1. Classify what the change touches: limited resource, webhook or payment, client input, auth or
   data ownership, a large mixed file, or tests. Read the matching references below.
2. Read the project's `AGENTS.md` and its data layer first: how it connects to the database, which
   role queries run as, the existing test setup. Follow its patterns rather than adding a library.
3. Write the behaviour sentences (`describe`/`it`, "when ..., then ...") for the change, including
   repetition, limits and access by another user, and show them in your plan or report. They are
   the expected behaviour; a test written from a wrong sentence passes with full confidence. Where
   the workflow has an owner who confirms behaviour, get them confirmed before writing tests.
4. Implement with the database enforcing the invariant, then the integration tests from those
   sentences. Run the project's full test command.
5. Report what is protected and how, the tests that prove it, and anything left unverified.

### Read-only audit

When asked to audit a project or a part of it: change nothing, run only read-only commands, and
report findings per concept with risk, file and line, and the fix, top five risks first. Read
[references/audit.md](references/audit.md) for the checklist and output format.

### New project

When setting up a new project's server and data layer, or adding the first table with user data,
follow [references/new-project.md](references/new-project.md): ownership columns, row-level
security with a non-login app role, the tests that fail on a table without policies, start-up
work safe to run twice, and the integration-test harness.

## Going further

- [references/race-conditions.md](references/race-conditions.md): read when code reads a value,
  decides, then writes it (stock, credits, coupons, seats, invitations, counters, "create if
  missing"), or when a process may run as several copies.
- [references/idempotency.md](references/idempotency.md): read for webhooks, calls to a payment or
  other provider that charge or create, endpoints that create orders or payments, and jobs that
  can be retried.
- [references/client-trust.md](references/client-trust.md): read when a request carries prices,
  amounts, roles, limits or IDs of other records, when adding env vars, and when writing or
  reviewing row-level security policies.
- [references/refactoring.md](references/refactoring.md): read before splitting a large file that
  mixes UI, business rules and data access.
- [references/integration-tests.md](references/integration-tests.md): read when writing or fixing
  tests for server flows, or when a project has no test database yet.
- [references/audit.md](references/audit.md): read for a read-only audit.
- [references/new-project.md](references/new-project.md): read when starting a project or its
  data layer.
