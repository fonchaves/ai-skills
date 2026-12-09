# Integration tests

An integration test calls the real route or server action, against a real test database, and fakes
only external services (payment provider, email, LLM APIs). It is the level that catches the bugs in
this skill: races, duplicate webhooks, missing ownership checks.

- **Unit tests that mock everything** pass without exercising the query, the constraint or the
  policy, so they can't catch a race or a leak. Keep unit tests for pure functions.
- **End-to-end browser tests** (Playwright) are slow and flaky for this; keep them for a few user
  journeys, and for checks that need several copies of the app running.

## Behaviour sentences first

Write the `describe`/`it` sentences before the test bodies, as "when ..., then ...". They are the
specification: a test written from a wrong sentence passes with the same confidence as a right one,
so show the sentences to whoever owns the behaviour (in the plan, the report or the pull request).
When the project's workflow has an owner or developer who confirms behaviour, get the sentences
confirmed before writing the tests: an agent can't tell a wrong expectation from a right one, and a
test written first anchors the review on code instead of on what should happen. Name each test
after its sentence. Cover:

- **Happy path**: the normal case works.
- **Expected errors**: declined payment, invalid field, missing permission; the right status and
  nothing written.
- **Repetition**: double click, duplicate webhook, two simultaneous requests (`Promise.all`); one
  effect.
- **Limits**: zero stock, last unit, expired plan, quota reached, zero or negative amounts, empty
  input.
- **Improper access**: user A reads, changes or deletes user B's record by ID; refused, and B's
  data unchanged.

## Rules

- **Mock only external services.** Never mock the database or the rule under test: the test then
  checks the mock.
- **A separate test database**, never a shared dev or production one. Postgres in Docker or a local
  instance, migrated by the same migrations as production, reset between tests by truncating. A
  transaction rolled back per test is faster but puts every request on one connection, which
  serializes concurrent requests and hides races. Row-level security tests run only against a
  real database with the real roles, never production.
- **Connect as the app connects.** If production queries run as a restricted role under RLS, the
  tests do too; tests as the owner role pass while the policies are broken.
- **One command runs everything** (`npm test`, `bun test`), including setup of the test database,
  so every agent and CI run the same thing.
- **Never delete, skip or weaken a test to make it pass**: no removed assertions, loosened
  expectations, `.skip`, `.only`, or a new mock of the database or the rule.
- **A test that fails on a real bug**: if the change needs the fix, fix the code. If the bug is
  outside the change, don't commit the failing test with it: open a follow-up issue with the bug
  and the test that reproduces it, which lands with the fix. Merge gates require green checks, so a
  red test blocks an unrelated change; carried with its bug, the test keeps its value. An existing
  test failing on the main branch for a pre-existing bug is never skipped: stop and ask the owner,
  who decides on a prerequisite fix.
- **A test that looks wrong**: stop and ask, or report it. Changing a test's expectation is changing
  the specified behaviour, which isn't the implementer's call.

## Project-wide database tests

Tests that guard the schema itself, worth having once per project:

- Every table has row-level security enabled and at least one policy (fails on a new table without).
- Deleting a user leaves no row of theirs in any table (every `user_id` cascades), and stored files
  are deleted too.
- The user-data export includes every table with user data.

They turn "remember to add the policy, the cascade and the export" into a failing check.

## Example

```ts
describe("POST /api/webhooks/payments", () => {
  it("when a paid event arrives, then the subscription becomes active", async () => { /* ... */ });
  it("when the same paid event arrives twice, then one subscription exists", async () => { /* ... */ });
  it("when the same paid event arrives twice at once, then one subscription exists", async () => {
    // Database-only effect: the second delivery waits for the first commit, then finds it done.
    const event = signedEvent("invoice.paid", { id: "evt_1" });
    const responses = await Promise.all([post(event), post(event)]);
    expect(responses.map((r) => r.status)).toEqual([200, 200]);
    expect(await countSubscriptions(account)).toBe(1);
  });
  it("when the signature is wrong, then nothing changes", async () => { /* ... */ });
});
```
