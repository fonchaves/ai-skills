# New project checklist

Set these up with the first table that holds user data. Each is cheap on day one and expensive to
retrofit once data and code depend on its absence.

## Data and ownership

- [ ] Every user-owned table has a `user_id` column referencing `users` with `ON DELETE CASCADE`,
      even with one user today: multi-tenancy can't be added cheaply later.
- [ ] Every query filters by the current user in code, in one data module (for example
      `src/server/db/`) that is the only place that talks to the database.
- [ ] Row-level security on every table, policies defined in the schema (Drizzle `pgPolicy`) so
      migrations carry them.
- [ ] A non-login app role, with no `BYPASSRLS` and owning nothing, that user queries run as through
      one helper (`withUser(userId, tx => ...)`: transaction, `SET LOCAL ROLE`, the user in a
      transaction-local setting the policies read). This holds only while server code alone
      connects. When clients reach the database directly, policies use the verified identity
      (`auth.uid()`) instead ([client-trust.md](client-trust.md)).
- [ ] The owner connection is used only by the migrator, sign-in and health check, and a lint rule
      (`no-restricted-imports`) rejects any other import of it.
- [ ] Tables that belong to no user: internal ones (counters, usage) refuse every row with grants
      revoked from the app role; shared data the app reads (catalogs, plans) gets a read-only
      policy and no write path.
- [ ] Anything that must reach another user's rows is a `SECURITY DEFINER` function doing one narrow
      thing, taking the user from the session setting (or the verified identity when clients reach
      the database directly), with `REVOKE ALL ... FROM PUBLIC`, `GRANT EXECUTE` to the app role
      only, and `SET search_path = pg_catalog, pg_temp` with schema-qualified names, or `public,
      pg_temp` once no untrusted role can create in `public` ([client-trust.md](client-trust.md)).
- [ ] Sensitive fields (role, balance, plan, payment status) are written only by server code, never
      by a policy that lets the user update their row freely.

If the project uses Supabase, browser queries go straight to the database: RLS is the only barrier,
policies use `auth.uid()`, and the `service_role` key stays on the server.

## Concurrency

- [ ] Invariants on limited resources are constraints, conditional updates or row locks
      ([race-conditions.md](race-conditions.md)).
- [ ] No state that must hold across requests in process memory; assume the web and workers run
      as several copies.
- [ ] Migrations run in the migrator before any copy serves, under the blocking
      `pg_advisory_lock` (not try-and-skip); seed and config rows written at start-up are
      idempotent writes (`ON CONFLICT (<key>)`), since a lock alone lets the second copy write
      again ([race-conditions.md](race-conditions.md)).
- [ ] Long or retried work runs as jobs that carry IDs only and are idempotent.
- [ ] Webhooks and charging endpoints follow [idempotency.md](idempotency.md) from the first one:
      raw-body signature, an operation record unique on its key, with a lease for external effects.

## Secrets

- [ ] Secrets only in server-only env vars; browser-prefixed vars reviewed as public by design.
- [ ] Server-only modules guarded (`import "server-only"` in Next.js) so a client import fails the
      build.
- [ ] `.env` files ignored by git, with an `.env.example` holding names only.

## Tests

- [ ] A separate test database, migrated by the production migrations, set up by the test command.
- [ ] Tests query as the app role, so RLS applies to them.
- [ ] Database tests that fail when a table lacks RLS or a policy, when a deleted user's rows
      survive in any table, and when the user-data export misses a table
      ([integration-tests.md](integration-tests.md)).
- [ ] One command runs every test; CI runs it.
- [ ] If there are end-to-end tests, a way to run two copies of the web (an env var such as
      `E2E_WEB_COPIES=2`) to catch state kept in memory.

## Write it down

Record these rules in the project's `AGENTS.md` (ownership, the app role, where the owner
connection is allowed, what a new table needs), so every agent that changes the project follows
them without loading this skill.
