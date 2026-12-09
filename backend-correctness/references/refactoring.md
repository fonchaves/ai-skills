# Refactoring a large mixed file

**A file nobody wants to open, where every change breaks something elsewhere**: it mixes UI,
business rules and data or external-service access, so a change to one drags the others. Split it
by responsibility, without changing what it does.

## Map before moving

1. Sort every function, component and block into one of three: **UI** (rendering, local state,
   event handlers), **business rules** (calculations, decisions, validation that matters), **data
   and external services** (database queries, payment and email providers, other APIs).
2. Note what crosses: shared mutable state, globals, duplicated logic, rules buried in handlers.
3. Propose where each piece goes, following the structure the project already uses (its service
   layer, its `db/` module, its component folders). No new framework, library or pattern: a
   refactor that also introduces an architecture can't be reviewed as a refactor.
4. Plan small steps, each moving one piece and leaving the app working.

## Characterization tests first

Before step one, make sure tests cover the file's behaviour through its public surface (routes,
exported functions, rendered output). If they don't, write characterization tests that record what
it does today, **even where that looks wrong**: the point is to detect change, not to judge it.
Prefer integration tests through the real route (see
[integration-tests.md](integration-tests.md)); a test that mocks the module being split breaks with
every move and proves nothing.

## Moving

- Keep every public name: routes, exported functions, component props, database columns, API
  fields. Renaming them is a separate change other code and other people depend on.
- One step, then the full test command, then the next step. A failing test means the step changed
  behaviour: undo or fix the move, never the test.
- **Don't fix bugs during the refactor.** Each fix changes behaviour the characterization tests
  recorded, and mixed into a move it can't be reviewed or reverted on its own. List each bug found
  (file, line, what's wrong) in the report or as follow-up issues, and fix them after, one change
  each, updating the recorded behaviour with the fix.
- Don't change business rules, even obvious improvements: same reason.

## Done means

The file is split, every test passes unchanged, the public surface is the same, and the report
lists what moved where and the bugs found.
