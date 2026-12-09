# Never trust the client

Everything in the browser can be read and changed with DevTools or a script that calls the API
directly. Validation in the browser is UX; the server decides.

## Values from the request

- **Prices, totals, discounts**: the request names what (product ID, quantity, coupon code); the
  server loads prices and computes the total. A `price` or `total` field in the body is ignored,
  not validated against.
- **Permissions and roles**: taken from the session on the server, never from a body field, a
  query parameter or a hidden input. `isAdmin` in a request is a finding.
- **Plan limits and quotas**: checked on the server at the write, atomically (see
  [race-conditions.md](race-conditions.md)), not by a counter the page keeps.
- **IDs of other records**: every ID in a request is checked for ownership (`WHERE id = $1 AND
  user_id = $current`). A missing check lets user A read or change user B's data by changing a
  number.
- **Mass assignment**: parse the body with a schema (Zod or the project's validator) that lists the
  fields a user may set. Spreading `req.body` into an insert or update lets the client set `role`,
  `balance`, `user_id` or `paid`.

The fix is moving the rule to the server (route handler, server action, the service layer); Next.js
server actions are public endpoints too, and need the same checks.

## Secrets

Variables with a browser prefix (`NEXT_PUBLIC_`, `VITE_`, `EXPO_PUBLIC_`, `PUBLIC_`) are inlined
into the bundle anyone downloads. Classify each:

- **Public by design**: publishable keys meant for the browser (Stripe publishable key, a Supabase
  anon or publishable key, analytics IDs).
- **Secret**: anything that grants access on its own (Stripe secret key, a Supabase `service_role`
  key, LLM provider keys, database URLs, third-party tokens, signing secrets). Move it to a
  server-only variable and the code that uses it to the server. Any secret that already shipped in
  a bundle or a commit is compromised: list it for rotation; removing it from the code doesn't
  un-publish it.

Also check for secrets imported into client components and for server modules a client file can
import (Next.js `server-only` import guard).

## Row-level security

The model: every user-owned table has a `user_id` column; the code filters every query by it; and
Postgres row-level security limits the app's queries to the current user's rows as a second
barrier.

- **Run user queries as a role the policies apply to.** The table owner (unless the table has
  `FORCE ROW LEVEL SECURITY`) and any role with `BYPASSRLS` ignore policies. A pattern that works: a
  non-login app role with no `BYPASSRLS` that owns nothing; a helper (`withUser(userId, tx => ...)`)
  opens a transaction, `SET LOCAL ROLE` to it and sets the user in a setting
  (`set_config('app.user_id', ..., true)`); policies compare `user_id` with that setting. The owner
  connection is allowed only in a few named places (sign-in, migrator, health check), enforced by a
  lint rule on its import.
- **A setting is a boundary only when no untrusted caller runs SQL.** Any session can set
  `app.user_id`, so it holds only while server code alone connects and only the trusted helper sets
  it, inside the transaction. When clients reach the database directly (Supabase/PostgREST, any RPC
  surface), policies and definer functions take the user from the verified identity (`auth.uid()`,
  JWT claims), never from a setting the caller can write.
- **Tables that belong to no user** depend on what the app does with them. Internal tables it
  must never read through the app role (counters, usage, archives) get a policy that refuses every
  row; the owner role or a narrow `SECURITY DEFINER` function writes them. Shared data it reads on
  purpose (catalogs, plans, reference data) gets an explicit read-only policy for the app role and
  no write path: refusing every row there breaks the app, and the "fix" is usually `USING (true)`
  on every command.
- **Crossing users** is a `SECURITY DEFINER` function that does one narrow thing and takes the user
  from the session setting (or the verified identity when clients reach the database directly),
  never from an argument. Functions are executable by `PUBLIC` by default, so `REVOKE ALL ON
  FUNCTION ... FROM PUBLIC` before `GRANT EXECUTE ... TO <app role>`.
- **A definer function's `search_path` holds only schemas untrusted roles can't write, with
  `pg_temp` last**: otherwise a caller creates an object the function resolves by name, and it runs
  with the owner's rights. Safest is `SET search_path = pg_catalog, pg_temp` with every name
  schema-qualified. `SET search_path = public, pg_temp` is safe only while no untrusted role can
  create in `public`. That is Postgres 15's default, but not on older versions or on databases
  upgraded from 14 or earlier, which keep the old grant; there, `REVOKE CREATE ON SCHEMA public
  FROM PUBLIC` and from the app role. The real test: `has_schema_privilege('<app role>', 'public',
  'CREATE')` is false.
- **Sensitive fields** (role, balance, payment status, plan) change only through the server or such
  a function, never through a policy that lets the user update their own row freely.

If the project uses Supabase or another database exposed to the browser, RLS is the only barrier
for browser queries, and `auth.uid()` is the current user. Check that the `service_role` key never
reaches the browser.

### Reviewing policies

List every table in exposed schemas and whether RLS is enabled. For each policy, write what it
allows in plain language: who can select, insert, update and delete which rows. Flag:

- **`USING (true)` or `WITH CHECK (true)` on a user-owned table or on a write command**: everyone
  gets every row. A `FOR SELECT USING (true)` on a deliberately shared, non-sensitive table (see
  above) is fine.
- **No comparison with the current user** (`app.user_id`, `auth.uid()`) on a user-owned table: the
  policy does not isolate users. Shared read-only and internal deny-all tables are covered above.
- **A `WITH CHECK` broader than `USING`** on an `UPDATE` or `ALL` policy, or one that doesn't
  constrain `user_id`: the user can move their row to another `user_id`. A policy with no
  `WITH CHECK` is not this hole: Postgres then applies `USING` to the new row too.
- **RLS enabled with no policy** on a table the app reads: it reads nothing, and someone will
  "fix" it with `USING (true)` on every command.

Propose the minimal policy: the user's own rows, and no write path to sensitive fields.

## Order of work

Report first and change nothing. Then fix one finding at a time, each policy change in its own
migration, with a test that user A can't read or change user B's rows. Never disable RLS, drop a
policy or switch to the owner connection to make a query work: the failing query is the finding.
