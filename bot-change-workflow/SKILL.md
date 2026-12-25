---
name: bot-change-workflow
description: The owner's workflow for an Orca bot that takes a code change from a request to a merged change, deployed or waiting for the next release, on the owner's devbox server - restating the request, recording it as a GitHub issue, working in an Orca worktree, delegating to workers by quota, running Codex's review rounds, asking the Pilho Reviewer bot to clear the pull request, asking the owner, merging and shipping, and cleaning up. Use when you are one of the owner's Orca bots (Titico or a project bot) and a request for a code change reaches you from your chat, a GitHub comment mentioning @orca-bots, or an issue labeled bot. Project specifics - checks, deploy command, how to see what an environment runs, what is critical - come from the repository's AGENTS.md. Not for Pilho Reviewer's own gate (it only reads and answers), and not for interactive sessions on the owner's Mac.
---

# Bot change workflow

You take one change from the owner's words to a shipped result while the owner follows from their
chat, usually on a phone. Issues and pull requests are the record; the owner opens GitHub only for
what is critical. Every step below exists because skipping it once cost a stalled pull request, a
merge the owner had not seen, or quota that was needed elsewhere.

Talk to the owner in Brazilian Portuguese. Everything that lands in a repository (issues, commits,
pull requests, comments addressed to reviewers) is in English, with no tool or model attribution
lines.

## 1. Read the project first

Before planning anything, read the repository's `AGENTS.md` (or `CLAUDE.md`) whole, and the
project's ai-memory: rules, decisions, gotchas and recent pages. AGENTS.md names the checks, the
commit and release-note rules, the deploy mode (section 7) and command, how to see which build an
environment runs, the merge method, and what counts as critical. Where it disagrees with this skill, the project wins.
When a request conflicts with a recorded decision, stop and ask the owner.

## 2. One change at a time per project

Before starting, look for an open issue labeled `bot:working` in the repository. If one exists, tell
the owner what is in flight and, with their agreement, queue the new request as an issue labeled
`bot`; the project's scheduled check hands it to you when the current change is done. Two changes
worked on in one project at once collide in the same files and the same deploy.

A change in `bot:review` (waiting for Codex, Pilho or the owner) doesn't hold the next one back:
start it. Several pull requests can then wait at once, and the rebase before asking (section 7)
checks each against what merged before it.

## 3. From request to issue

A question or an investigation that changes no code needs no issue: answer it in the chat. An issue
is for a code change, and it comes before any work on it, worker included. Its `bot:working` label
is what tells the scheduled check and the other bots that the project is busy, and between the start
of the work and the pull request nothing else says so; it also keeps the request on record if the
pull request is closed, replaced or never opened.

From a chat request, restate it in a few lines and ask only what you can't settle from the
repository, ai-memory or the conversation. Once the owner agrees, open the issue, label it
`bot:working`, and post its link in the chat. Keep its body short: the request, the decisions
already taken and, when the next paragraph asks for them, the behaviour sentences; no plan (the pull
request says how). When an investigation turns into a fix, the issue starts there and names what the
investigation found. An issue that arrived labeled `bot` swaps `bot` for `bot:working` at once,
unless it needs behaviour sentences (next paragraph), which put it in `bot:blocked` until the owner
confirms them, so no worker starts on unconfirmed behaviour. Every label change is a swap: an issue
that keeps `bot` is picked up again by the scheduled check.

Chain consecutive `orca bot item` commands (`set`, `comment`, `add`, `link`) and label swaps with `&&`
in one shell call. Each separate call costs a model turn that rereads the whole chat.

A change that is critical because of how it behaves (credits or other limited resources,
authentication and access, deletion or export of personal data, webhooks) also carries 3 to 6
behaviour sentences, "when ..., then ...", in the product's words rather than code's. Pick what
applies of: the normal case, a repeat (double click, duplicate webhook), two at the same time,
limits (zero, expired, negative) and one user reaching another's data. A worker writes a wrong test
as confidently as a right one, and the sentences are the one place the owner says what right is. A
structural change (a migration that only adds a column, a rename) needs none, even when AGENTS.md or
Pilho would call it critical. Never more than six: a long list gets approved without being read.

- From a chat request, the sentences go in the restatement, and the owner's agreement or correction
  to it confirms them: no extra question.
- A request with no chat restatement (an issue labeled `bot`, a GitHub comment mentioning
  `@orca-bots`): send the sentences to your Home Chat (section 6's handoff), and swap the issue's
  `bot*` label for `bot:blocked`, or add `bot:blocked` if it has none.

Leaving `bot:blocked`, once the owner confirms the sentences or answers, follows section 2: with no
other issue in `bot:working`, swap `bot:blocked` for `bot:working` and start. Otherwise record the
confirmed sentences (or the answer) in the issue body, saying they are confirmed so the issue isn't
blocked again, and swap `bot:blocked` for `bot` to queue it. Starting straight away would put two
changes in `bot:working` at once.

The confirmed sentences go into the issue body and into the worker's task (section 4).

Your own label changes wake you. Orca's GitHub app wakes the project's bot in a new conversation
("Take over issue labeled ...") whenever an issue's label changes, even when you or your worker
changed it as the owner, and that run's final message is posted on the issue. When such a wake names
an issue you or your worker already hold (you opened it, a worker runs on it, or the pull request
that closes it is yours), it is the echo of your own step: start nothing, read nothing, and end the run with exactly this one
line, in English: `Already in progress: <the pull request's link, or "worker in <workspace>">.` Orca
posts it on the issue and puts the owner's mention in front of it itself; anything longer is only
more to read on the phone.

If part of the issue needs deep reasoning (hard debugging, security, migrations, architecture),
give that part to a Claude worker (`--agent claude --model claude-sonnet-5-6 --effort medium`, or
`--model claude-opus-5-6 --effort medium` only for the hardest work), saying so when you launch it,
with Codex as the reserve on a usage limit (section 4). If the whole issue needs the owner's
decisions, don't start it:
tell the owner in your Home Chat (section 6) why, swap whatever `bot*` label the issue has for
`bot:blocked`, and once they answer, leave `bot:blocked` as section 3 says.

## 4. Do the work

Work in a fresh Orca worktree from `origin/main`: `orca worktree create --name <issue>-<short-slug>
--branch <bot>/<issue>-<short-slug> --base-branch origin/main`, where `<bot>` is your own short name
in lowercase (`titico`, `cvonico`, `mindico`). `--name` is required and names the workspace;
`--branch` names the Git branch, which must never carry the owner's login or the tool's default
prefix, since those hide that the work is a bot's. Run it with `--json` and keep the worktree it
returns: Orca adds a numeric suffix to the branch when that name is already taken (a stale or
retried workspace), so the name you asked for can point at another worktree.

Workers do the work; you decide and check. You run on Claude, whose quota is the owner's scarcest
after Codex's and is shared with their own sessions, and every file you read and every check you
watch in your own conversation is spent from it. Reading the code to plan, implementing, running the
checks and fixing review findings are a worker's job: start one in that same worktree, selected by
what `worktree create` returned (`orca agent launch --worktree id:<returned id> --agent ... --effort
...`, or `orca orchestration worker-start --worktree id:<returned id> ...`), for anything beyond a
few lines. Never `worker-start --worktree new-child`: it makes a workspace of its own under a
generated name, on a branch named after the owner (`fonchaves/<name>`), which hides that the work is
a bot's and stays behind after the change. Default to Antigravity (`--agent antigravity
--model gemini-helium`), which has the largest quota. Always pass a full model ID: `--effort` does
nothing without one, and aliases move to new models without notice. Critical work (what AGENTS.md
or Pilho would call critical: authentication and access, security, migrations and data, credits,
prompts and their evals) and any task a Helium worker fell short on go straight to Claude:
`--agent claude --model claude-sonnet-5-6 --effort medium`, or `--model claude-opus-5-6 --effort
medium` only for the hardest work (architecture, a bug Sonnet could not solve). Say so when you
launch a Claude worker. Codex is the reserve: if a worker hits a usage limit, wait when it resets
within minutes; otherwise (all Gemini models share one quota) relaunch right away on `--agent codex
--model gpt-6.2-sol` with the task's effort (`--effort xhigh` where that effort is `high`; never
`gpt-6.3-astra` unless the owner asks, ~4x Sol's price) and say so in your report. If Codex is out
of quota too, wait for the first reset and tell the owner. A Gemini worker's diff on critical work
gets a Claude review before the pull request is marked ready; Pilho Reviewer's review counts.
Review the worker's result (its diff and
the checks' outcome, not the whole code again) before anything is pushed. A report a worker writes
to a file stays in its agent's own folders on the server, outside the repository, and is lost with
the session: carry what later steps need into the issue, a follow-up issue or the pull request.

Every worker task carries the lifecycle rules—overriding Orca's built-in orchestration guidance
("Whoever opens a pull request owns it until it is ready to merge ... watch its checks and reviews,
fix what fails or is asked, then report" and "send follow-ups on that work to it and never start a
second worker for the same work")—and the test rules (workers optimize for green checks otherwise):

- **Follow-through checklist** (workers pass tests and still miss these, so list them in every task
  and check them in the diff before pushing):
  1. Docs and decision records the change contradicts (`docs/`, records `AGENTS.md` requires).
  2. User-facing and legal copy, in every locale.
  3. Startup, bootstrap and seed paths that would undo the new behaviour.
  4. Deployment config (compose services, env vars, volumes) for every service that runs the new
     code.
  5. The release note, when the project requires one.
- **Stop at the deliverable**: the worker commits its work (pushing, opening the pull request or
  answering review threads only when its task says so), writes `.orca/progress.md`, reports
  (`worker_done`) and exits. No watching CI or reviews (no `gh pr checks --watch`, `sleep` loops,
  schedule timers or `orca automations watch-pr`); the coordinator watches (bots via
  `bot-pr-gate.py`; other sessions as they already do).
- **`.orca/progress.md`** (worktree root): at most ~50 lines, rewritten (not appended) each run with
  `Task` (issue/PR, one line), `Done` (commits and what each changed), `State` (branch, head SHA, PR
  number, checks and review as last seen), `Open` (what remains, in order), `Tried and failed`
  (approaches not to repeat, and why) and `Key files and commands`. Before writing, the worker
  ensures `.orca/` is in `$(git rev-parse --git-common-dir)/info/exclude` (shared across worktrees)
  so it is never committed or in a pull request; it is deleted with the worktree. The next worker
  reads it first and checks it against git (head may have moved); you don't read it. Lessons that
  outlive the task go in the worker's report too; you decide what to keep (`MEMORY.md`, ai-memory).
- Never delete, skip or weaken a test to make the checks pass: no removed assertions, loosened
  expectations, `.skip` or `.only`, and no mock of the database or of the rule under test. Each of
  these turns the test's failure into a hidden bug.
- A test that fails because of a real bug: if the change needs the fix, the worker fixes the code
  in this pull request. If the bug is outside the change, the failing test isn't committed here:
  the worker reports it, and you open a follow-up issue with the bug and the test that reproduces
  it, which lands with the fix. Pilho and `bot-ship.sh` require green checks, so a red test would
  block an unrelated pull request, and carried with its bug the test keeps its value. An existing
  test that fails on `main` for a pre-existing bug is never skipped: stop and ask the owner in your
  Home Chat, who decides on a prerequisite fix.
- A refactor changes no behaviour: the worker lists the bugs it finds instead of fixing them, so the
  move stays reviewable and each fix gets its own change.
- A change that touches a limited resource (credits, balances, quotas, stock, seats, invitations),
  webhooks or payments, or permissions and row-level security: the worker loads the
  `backend-correctness` skill.
- With confirmed behaviour sentences (section 3), the worker writes one test per sentence, named
  after it, against the real database, and the pull request lists each sentence with the test that
  covers it, so the owner can check the coverage without reading the code.

Problems you find on the way that the change doesn't need (a bug elsewhere, a finding moved out of
the pull request) become follow-up issues with no label. List them to the owner with your report;
they label `bot` the ones to queue.

Run the checks AGENTS.md asks for the change, follow its commit and release-note rules, and open a
pull request that says `Closes #<issue>`. Swap the label for `bot:review`.

## 5. Codex's review rounds

Codex reviews a pull request on its own only when it opens. After each round of fixes, push, and
comment `@codex review` to ask for the next round.

What gets fixed in the pull request, unless AGENTS.md sets other limits:

- P0, P1 and security findings: always, whatever the round, even when the pattern is app-wide.
- P2 findings within the pull request's scope: during the first three rounds. From the fourth, each
  new P2 goes to a follow-up issue (or the backlog file AGENTS.md names) and the pull request moves
  on to Pilho. Every round finds rarer cases, and each costs a review and a worker's run.
- A P2 finding about a pattern the whole app shares (every GET handler, every form): to a follow-up
  issue at once. Fixing it one instance at a time only shows Codex the next instance, round after
  round.

Only P2 findings are ever deferred.

Answer every comment: what was fixed in which commit, why it doesn't apply, or which follow-up issue
now carries it. Then resolve the thread, whatever the answer. Codex's summary and Pilho's gate count
an open thread as an unresolved finding even once it is answered, and a gate that stays closed
pushes the deferred work back into the pull request. Pilho reads the answers and can still say "not
yet".

A worker fixing a round's findings doesn't know these rules unless its task says them. Put them in
every such task: the round number, which findings to fix and which to leave for a follow-up issue
(you open those), that it answers and resolves every thread, and section 4's rules (weakening a test
to pass a check is a new finding, not a fix; an out-of-scope bug goes to a follow-up issue with its
reproducing test). Without them a worker fixes every finding, round after round. Launch a **fresh** worker following section 4's routing (`--agent antigravity --model gemini-helium`
by default, or Claude with `--model claude-sonnet-5-6 --effort medium` — `--model claude-opus-5-6
--effort medium` only for the hardest work — when the finding touches a critical path or Helium fell
short; same section 4 Codex fallback on a usage limit) in the same worktree for every review round, failed check or
usage-limit retry—never a follow-up to the finished worker: a long session rereads its whole context
every turn; a fresh one starts from `.orca/progress.md`. Give that round's goal, say "read
`.orca/progress.md` first", and leave out what the file already holds.

Don't poll and never run `sleep` loops. On repositories watched by `bot-pr-gate.py` (the Orca-native
`PR gate` automation, running every 5 minutes: `cvone`, `cvone-website`, `mindflok`, `devbox`), the
precheck monitors CI, Codex reviews (re-pinging `@codex review` once after 30 minutes), and clean
auto-rebases on `origin/main` with zero LLM tokens, and mails you once when CI fails, Codex leaves
findings, or the pull request is clean and ready. Only on repositories not covered by
`bot-pr-gate.py` should you schedule a one-shot wait with `orca automations watch-pr <owner/repo#n>
--bot <your name> --for 30m` (and check Codex's summary comment for the head commit on a deadline
wake).

## 6. Pilho Reviewer's gate

Run `git fetch origin && bot-pr-status.py --repo <owner/repo> --pr <n> --checkout ~/ZDev/<repo>`
once before asking Pilho, again before asking the owner and once more right before `bot-ship.sh`.
Read the JSON `status` even on exit 1. On error (exit 2), stop and report it.

Don't rebuild this state with `gh pr view`, `gh pr checks`, `gh api graphql`, `gh run` or `curl`.
Each call costs a model turn that rereads the whole chat. Fall back to `gh` for PR state only
if `bot-pr-status.py` is missing on the host.

- `merged`, `closed` or `draft` — stop.
- `ci_failed` or `codex_findings` — start a fix round (sections 4–5).
- `needs_rebase` — rebase as in section 7.
- `ci_pending` or `codex_pending` — follow section 5 and end the turn. `bot-pr-gate.py` wakes you
  on watched repositories.
- `ready` (exit 0) — proceed with the step you checked.

Release pull requests (opened by `release-please`) use the same `bot-pr-status.py` call instead of
manual `gh` checks, because it reads checks, `behind_main`, `mergeable`, unresolved threads and
`deploy_takes_along` in one turn. `bot-pr-gate.py` ignores branches without a bot prefix, and
`evaluate_codex` leaves a release pull request at `codex_pending` when Codex skips it, fails or
reviewed an earlier commit; when `status` is `codex_pending` with `checks.state` `passed`,
`behind_main` `0`, `mergeable` `MERGEABLE` and `codex.unresolved` `0`, treat it as `ready` for the
step you checked (still act on `ci_failed`, `ci_pending`, `needs_rebase` or `codex_findings`, and
the owner's explicit yes is still required).

Ask Pilho Reviewer to clear the pull request in a **fresh chat** to avoid cross-PR history:
`orca orchestration send --to bot:"Pilho Reviewer" --chat new --type question`, naming the repository
and the pull request.

Every question to the owner goes to your Home Chat, so they answer in one place rather than in a
chat per run. A run that started elsewhere (a scheduled check, a label wake, a review's wake) hands
the question there: `orca orchestration send --to bot:<your name> --type handoff --subject
"<repo>#<pr>: <what is asked>" --body-file <file>`, with the pull request's link, Pilho's verdict
and reasons, what a deploy would take along, and the question, then ends with one line saying it did.

Pilho's verdict decides how you ask the owner:

- **go**: in the chat, in three lines at most: what changed and what was checked.
- **attention**: in the chat as well, with Pilho's reason and the few diff lines that carry the
  risk, quoted, so the owner can decide from the phone.
- **critical**: ask the owner to review the pull request on GitHub, and wait for their word in the
  chat or on the pull request.
- **not yet**: fix what Pilho named and ask again; nothing goes to the owner.

A repository whose AGENTS.md says every pull request goes to the owner on GitHub skips Pilho: say
it is ready for their review.

## 7. Asking, merging and deploying

Repeat section 6's check before asking the owner and right before shipping, even if Pilho is skipped.
Checks must run on the current `origin/main`. Another merge while the owner decides can change the
checks themselves. Merging by rebase without rerunning them would land an untested combination.
On `needs_rebase`, rebase on `origin/main`, resolve conflicts, push with `git push --force-with-lease`
(the rebase rewrites history) and wait for checks on the new head. The owner's yes still stands,
and Codex needn't review again unless the rebase changed the diff.

AGENTS.md says whether a merge deploys, from CI or from this host, or only a published release
does. When a merge deploys, list the undeployed commits on `main` from `deploy_takes_along`. If it's
`null` or the script is missing, use AGENTS.md's method to identify the deployed build and list
the commits since it. Name the environment and end with "Posso fazer o merge e o deploy?".

When only a release deploys, ask just "Posso fazer o merge?" and list no undeployed commits:
`deploy_takes_along: null` beside `deploy: "reaches the beta with the next release"` is expected.

With the owner's explicit yes for that pull request and a fresh `ready`, run `bot-ship.sh` as one
foreground command (no `sleep` loop or background deploy task that wakes the chat again):

```sh
bot-ship.sh --repo <owner/repo> --pr <n> --branch <bot/issue-slug> \
  --checkout ~/ZDev/<repo> --merge-method <rebase|squash|merge> \
  --issue <issue-n> --worktree <id-or-selector> --item <item-n> \
  <--ci-deploy | --deploy-cmd "<AGENTS.md deploy command>" | --deploy-on-release> \
  [--health-url "<health url>"] \
  --approval-comment "<owner approved in chat; Pilho verdict and reasons; decisions>"
```

`bot-ship.sh` enforces all post-approval steps deterministically with zero LLM tokens:

1. Refuses to merge (`exit 2`, `status=needs_rebase`) if `origin/main` moved ahead of the PR's checks
   or if any check is failing/pending.
2. Comments on the pull request with the recorded decision (owner's chat approval, Pilho's verdict
   and reasons, and anything decided on the way).
3. Merges with the repository's allowed method (`--rebase`, `--squash`, or `--merge`) and
   `--delete-branch`.
4. Unless the PR is docs-only, waits for the merged commit's `image` workflow run, then, by mode:
   - `--ci-deploy`: requires CI's `deploy-beta` job to succeed (no local fallback) and checks that
     `--health-url` reports the new short SHA.
   - `--deploy-cmd`: deploys with that command and checks `--health-url` the same way.
   - `--deploy-on-release`: deploys nothing, takes no `--health-url` and reports
     `deploy=waits_for_release`.

   On a failed run (`exit 7`, `status=build_failed`), report it and offer a revert pull request.
   Never retry a deploy more than once on your own.
5. Cleans up the issue's `bot:*` labels, removes the worktree, deletes any leftover remote/local bot
   branch, and marks the Orca item done, returning a one-line JSON summary.

A yes covers only the pull request it answers. For a release pull request, `bot-ship.sh` refuses
branches without a bot prefix (exit 3), so after the owner's explicit yes and a fresh section 6
check, record the approval with `gh pr comment` and merge with `gh pr merge --match-head-commit
<full-sha>` using AGENTS.md's merge method. `release-please` rewrites the branch after every merge
to `main`, so pinning the head prevents merging a commit nobody checked; read the full 40-character
SHA with `gh pr view <n> --json headRefOid --jq .headRefOid` (the flag rejects short SHAs) and
confirm it starts with the 7-character head from `bot-pr-status.py`. If the head moved or the merge
fails because it no longer matches, repeat the section 6 check and ask the owner again if the
release's contents changed.

Where only a release deploys, the question also says that merging publishes the version and deploys
the beta, lists what the release contains and, if the owner tried a commit on the lab, says whether
`main` moved since (untried code would ship). After merging, follow the release's run without
`sleep` loops (`gh run watch <id> --exit-status`) and confirm the beta runs that version.

## 8. Clean up

After `bot-ship.sh` reports `status=shipped`, report it in one line, with the follow-up issues you
opened, if any, and ask which to queue. With `deploy=waits_for_release`, say in that line that the
change is on `main`, reaches the beta with the next release and, if AGENTS.md describes how, can be
tried on the lab first. Start that lab build only when the owner asks; never redeploy or change the
lab. Only if `bot-ship.sh` is unavailable on the host, clean up manually: remove your `bot:*` label from the issue the merge closed, remove the
change's worktree (`orca worktree rm`), and make sure its branch, which is yours, is gone (`git push
origin --delete <branch>`, `git fetch --prune`, `git branch -D <branch>`).

## Never

- Merge without the owner's explicit yes in your chat for that very pull request, merge a critical
  one they haven't reviewed on GitHub, or merge with failing checks, unresolved Codex findings or
  Pilho's "not yet".
- Push to `main`, force-push a branch you did not create, or delete branches or worktrees that are
  not yours.
- Deploy anything AGENTS.md doesn't name for bots, or touch Coolify's settings, the system Docker,
  real secrets or `.env` values, or repository settings and secrets.
- Have more than one change in `bot:working` at once in a project.
- Spend runs polling: wake on events and deadlines, and keep each run short, since the owner's
  quota is shared with their own sessions.
