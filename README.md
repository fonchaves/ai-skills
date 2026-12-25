# ai-skills

Agent Skills for AI coding agents. Each skill is a folder with a `SKILL.md` file and the
references and scripts it loads when needed. The format is the open Agent Skills format, so the
same folder works in Claude Code, OpenAI Codex, Google Antigravity and any other agent that reads
`SKILL.md`.

## Skills

| Skill | What it does | Needs |
|---|---|---|
| [penpot-design](penpot-design/SKILL.md) | Designs in Penpot: screens, mockups, dashboards, UI kits, design systems, components, colour and type styles, light/dark themes, design tokens, prototypes, design-to-code and design-system audits. Ships a tested helper library, a 70-icon set and a list of the Penpot API traps that break designs or hang the plugin. | A Penpot MCP server, with the Penpot MCP plugin open in the file you want to edit. |
| [brainstorm-gaps](brainstorm-gaps/SKILL.md) | Stress-tests an idea, project or plan to surface what you aren't seeing: unstated assumptions, failure modes, dismissed alternatives, hidden costs. Asks short rounds of ranked questions, each with a recommended answer and the cheapest way to check it, and stops early. Writes no files. | Nothing. Loads only when you name it or ask for blind spots. |
| [bot-change-workflow](bot-change-workflow/SKILL.md) | The owner's workflow for an Orca bot on the devbox server: from a request in its chat (or an issue or GitHub mention) to an issue, a pull request, Codex's review rounds, the Pilho Reviewer gate, the owner's yes, the merge, the deploy (or the wait for a release) and the clean-up. Project specifics come from each repository's `AGENTS.md`. | Orca bots on the devbox server, `gh` signed in, Codex reviewing pull requests on GitHub. |
| [backend-correctness](backend-correctness/SKILL.md) | Keeps server code correct under concurrency, retries and hostile clients: race conditions on limited resources fixed in the database, idempotent webhooks and payment calls, server-side prices and permissions, secrets kept off the browser, row-level security as a second barrier, behaviour-preserving refactors, and integration tests against a real test database. Also runs a read-only backend audit and a new-project checklist. | Nothing. Examples assume Postgres with Drizzle, Next.js and Vitest or `bun test`. |
| [spotnote-setup](spotnote-setup/SKILL.md) | Sets up Spotnote for one beta or lab instance and diagnoses a missing widget or notes that never become GitHub issues. | A host app using `@fonchaves/spotnote` 0.7.0 or later (schema v2 only), Docker, Coolify, the project’s Orca bot on devbox and the owner for secret entry and user enablement. |
| [release-notes](release-notes/SKILL.md) | Picks the Conventional Commits type that decides a change's semver bump, and writes the release note users read, in each of the project's languages, as a per-change file that a script gathers at release. Reads the project's releasing guide, and can set one up with release-please. | A project whose releases a tool such as release-please numbers from commit types. |

## Installation

Clone the repository, then symlink each skill into the skills folder of your agent. With a
symlink, a `git pull` updates the installed skill.

```sh
git clone https://github.com/fonchaves/ai-skills.git
cd ai-skills

# Claude Code
ln -s "$PWD/penpot-design" ~/.claude/skills/penpot-design

# Codex
mkdir -p ~/.agents/skills && ln -s "$PWD/penpot-design" ~/.agents/skills/penpot-design

# Antigravity
mkdir -p ~/.gemini/config/skills && ln -s "$PWD/penpot-design" ~/.gemini/config/skills/penpot-design
```

| Agent | User-wide folder | Per-project folder |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` (older versions used `~/.codex/skills/`) | `.agents/skills/` |
| Antigravity | `~/.gemini/config/skills/` | `.agents/skills/` |

Start a new agent session after installing. Agents read the skill list when a session starts.

Orca bots don't read the user-wide folders: Orca links into each bot's session the skills it
finds in the `.agents/skills/` (or `.claude/skills/`) folder of the projects set as the bot's
skill sources. `.agents/skills/` here holds links to the skills meant for the owner's bots
(`bot-change-workflow`, `release-notes`, `backend-correctness`, `spotnote-setup`). Add this repository
as a bot's skill source in Orca to give it all four.

You don't need to name a skill when you ask for something. The agent reads each skill's
`description` and loads the skill when the request matches it. For example, with the Penpot MCP
connected, "design a login screen for a banking app" loads `penpot-design`.

## penpot-design

Setup:

1. Run a Penpot MCP server and register it with your agent.
2. In Penpot, open the file you want to work on and start the MCP plugin. The agent can only edit
   the file, and the page, that is open in that tab.

The skill loads `scripts/bootstrap.js` (the drawing helpers), `references/icons.js` and
`scripts/bulk.js` (batch operations) into the plugin as the work needs them. It reads the
reference files only when the task calls for them:

| Reference | Topic |
|---|---|
| [layout.md](penpot-design/references/layout.md) | Frame presets, platform chrome, vertical spacing budget |
| [design-system.md](penpot-design/references/design-system.md) | Library colours, typographies, components, documentation board |
| [theming.md](penpot-design/references/theming.md) | Light/dark variants and design tokens |
| [prototyping.md](penpot-design/references/prototyping.md) | Flows, interactions, overlays, transitions |
| [design-to-code.md](penpot-design/references/design-to-code.md) | Frames to HTML/CSS and React, token extraction |
| [design-system-audit.md](penpot-design/references/design-system-audit.md) | Palette drift, token migrations, WCAG AA, component consistency |
| [api-gotchas.md](penpot-design/references/api-gotchas.md) | Every known API trap, as symptom, cause and fix |

The behaviour documented here was observed on the Penpot build of September 2026. When the
connection drops, the plugin hangs or the MCP reports an error, check
[api-gotchas.md](penpot-design/references/api-gotchas.md) first.

## brainstorm-gaps

Start a message with it (`/brainstorm-gaps <idea>` in Claude Code, `$brainstorm-gaps <idea>` in
Codex), or name it anywhere in a longer request ("use brainstorm-gaps to find what this idea is
missing"). Its description limits it to explicit requests, either naming the skill or asking for
blind spots, gaps or risks, so ordinary requests don't load it.

A session plays the idea back as "you said" and "I'm assuming", then asks 3–5 ranked gaps per
round and ends with three lists: what was decided, the open bets, and the cheapest checks to run
first.

## backend-correctness

Loads when a change touches a limited resource (credits, balances, stock, coupons, seats), payments
or webhooks, permissions or row-level security, values from the client, browser-exposed secrets,
a large file to split, or integration tests for those flows; and when you ask for a backend audit
or set up a new project's data layer. `SKILL.md` holds the rules for every run and three modes
(implementing a change, a read-only audit reported in the chat or as GitHub issues, and a
new-project checklist); each topic has a reference it loads when the work needs it:

| Reference | Topic |
|---|---|
| [race-conditions.md](backend-correctness/references/race-conditions.md) | Read-decide-write races, fixed by constraint, conditional update or row lock |
| [idempotency.md](backend-correctness/references/idempotency.md) | Webhooks, idempotency keys, retried jobs |
| [client-trust.md](backend-correctness/references/client-trust.md) | Server-side values, secrets, row-level security policies |
| [refactoring.md](backend-correctness/references/refactoring.md) | Splitting a large mixed file without changing behaviour |
| [integration-tests.md](backend-correctness/references/integration-tests.md) | Behaviour sentences, real routes and test database, honest tests |
| [audit.md](backend-correctness/references/audit.md) | Read-only audit checklist and output |
| [new-project.md](backend-correctness/references/new-project.md) | Ownership, app role, RLS tests, start-up safety, test harness |

Adapted from Mano Deyvin's article
["Fundamentos de Engenharia de Software para Vibe Coders"](https://manodeyvin.com.br/p/fundamentos-de-engenharia-de-software).

## release-notes

Loads when you finish a change, commit or open a pull request in a project whose instructions ask
for release notes, or when you ask for a changelog entry or which bump a change deserves. It reads
the project's releasing guide (`docs/releasing.md` or wherever the agent instructions point), checks
each commit's type against whether a user would notice the change, and writes one note per change
in every language the project serves, using the words the product's interface already uses.

In a project with no guide, it offers to set one up from
[project-setup.md](release-notes/references/project-setup.md): release-please, the pending notes,
the script that gathers them at release, and the guide itself. The guide must work without the
skill, since agents in CI or on another machine may not have it.

## Repository layout

```
<skill-name>/
├── SKILL.md       # entry point: frontmatter (name, description) and the core workflow
├── references/    # detail the skill loads on demand
├── scripts/       # code the skill runs or injects
└── agents/        # optional host-specific config, e.g. openai.yaml for Codex
```

## Contributing

[AGENTS.md](AGENTS.md) has the conventions for adding or changing a skill: frontmatter rules,
file layout, how to check a change, and commit format. Coding agents working in this repository
read it automatically, and it applies to human contributors too.
