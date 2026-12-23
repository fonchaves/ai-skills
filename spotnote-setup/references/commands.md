# Commands for one instance

## Read-only checks

Use the target Docker host for 1–3. Set `app` and `worker` to the current container names.
Keep tracing off. Run whole pipelines so raw environment entries never reach the terminal.

### 1. Runtime configuration

```sh
for container in "$app" "$worker"; do
  printf '%s\n' "$container"
  docker inspect "$container" --format '{{json .Config.Env}}' |
    jq -r 'map(capture("^(?<key>[^=]+)=(?<value>.*)$"; "s")) | from_entries |
      ("SPOTNOTE_WEBHOOK_URL","SPOTNOTE_WEBHOOK_TOKEN","SPOTNOTE_DB_PATH",
       "SPOTNOTE_PROJECT","SPOTNOTE_APP_REPO") as $k |
      [$k, (if (.[$k] // "" | test("\\S")) then "set" else "unset" end)] | @tsv'
done
```

The worker needs only the path and project. The bearer token is optional on the app.

### 2. Enabled count

Check the host route for a project override first. The following assumes the Compose
project value is effective. Skip the query for an in-memory store because a new process
cannot see it. An absent file or table is different from a count of zero.

```sh
docker exec "$app" node -e '
  const path = process.env.SPOTNOTE_DB_PATH?.trim()
  const project = process.env.SPOTNOTE_PROJECT?.trim()
  if (!path || path === ":memory:" || !project) throw Error("Check path and project")
  const db = new (require("node:sqlite").DatabaseSync)(path, {readOnly:true})
  console.log(db.prepare("SELECT count(*) AS enabled FROM spotnote_enabled_users WHERE project = ? AND enabled = 1").get(project).enabled)
  db.close()
'
```

### 3. Internet route

Probe only the public root so the check cannot trigger a webhook.

```sh
docker exec "$app" node -e "fetch('https://hooks.orca.dev/').then(r=>console.log(r.status))"
```

### 4. Orca and the converter

Run as the Orca user on devbox with `/opt/orca-server/bin` on PATH. Set `bot` to the
project bot's name. Match the automation ID across both lists so similar names cannot
send you to the wrong instance. Look for `enabled: true` and hook state `live`.

```sh
orca-ide automations list --json |
  jq '.result.automations[] | select(.name | startswith("Spotnote")) | {id,name,enabled,agentId}'
orca-ide webhooks list --bot "$bot" --json |
  jq '.result.hooks[] | select(.automationName | startswith("Spotnote")) |
      {automationId,automationName,state,filters,lastCall:(.lastCall | if . then {at,state} else null end)}'
sed -n '/^ALLOWED_REPOS = {/,/^}/p' "$HOME/.local/bin/spotnote-to-issue.py"
grep -n schemaVersion ~/.local/bin/spotnote-to-issue.py
```

Starting with 0.7.0, `@fonchaves/spotnote` sends only `schemaVersion: 2`.
Keep the field because Orca and the converter both check it. Confirm both reject
missing or different versions.

Check the installed `ALLOWED_REPOS` mapping.
[Devbox PR #28](https://github.com/fonchaves/devbox/pull/28) maps `fonchaves/cvone` to `Cvonico Ops` and `fonchaves/mindflok` to `Mindico Ops`.
For a new project, add the exact approved repository and bot in devbox and deploy the
converter before relying on it. A missing mapping yields `repo not allowed`.

### 5. Coolify timestamps

Use the `capi METHOD PATH [JSON_FILE]` helper in devbox's `lab/README.md` on the owner's
Mac with the target app's `uuid`. It prefixes `/api/v1` and pipes the Keychain token from
`security find-generic-password` through `sed` to `curl -H @-` on stdin so the token
stays out of arguments, files and history. If unavailable, use the panel.

```sh
capi GET "/applications/$uuid/envs" |
  jq '.[] | select(.key == "SPOTNOTE_WEBHOOK_URL") | {key,updated_at}'
```

Compare with the last successful deployment's start time in Coolify's Deployments tab,
using the same time zone. A newer edit needs a redeploy.

## Setup changes

### Host application

Follow [Spotnote's integration guide](https://github.com/fonchaves/spotnote#readme)
for a missing widget or catch-all route. Use the host session's verified email for
`getUser` so a client cannot choose its identity. Check server overrides before relying
on environment defaults.

Mirror [cvone's Spotnote setup](https://github.com/fonchaves/cvone#spotnote) in the
target `compose.cloud.yml` or `compose.lab.yml`. Replace both placeholders.

```yaml
services:
  app:
    environment:
      SPOTNOTE_WEBHOOK_URL: ${SPOTNOTE_WEBHOOK_URL:-}
      SPOTNOTE_WEBHOOK_TOKEN: ${SPOTNOTE_WEBHOOK_TOKEN:-}
      SPOTNOTE_DB_PATH: ${SPOTNOTE_DB_PATH:-/var/lib/spotnote/spotnote.sqlite}
      SPOTNOTE_PROJECT: ${SPOTNOTE_PROJECT:-<project>}
      SPOTNOTE_APP_REPO: ${SPOTNOTE_APP_REPO:-<owner/repo>}
    volumes:
      - spotnote-data:/var/lib/spotnote
  worker:
    environment:
      SPOTNOTE_DB_PATH: ${SPOTNOTE_DB_PATH:-/var/lib/spotnote/spotnote.sqlite}
      SPOTNOTE_PROJECT: ${SPOTNOTE_PROJECT:-<project>}
    volumes:
      - spotnote-data:/var/lib/spotnote
volumes:
  spotnote-data:
```

Create `/var/lib/spotnote` in the Dockerfile and give the runtime user write access
so SQLite can create its files. List the variables in `.env.example` with blank secrets.
Keep all five server-only to avoid browser exposure. The server defaults `webhookUrl`
to `SPOTNOTE_WEBHOOK_URL` and sends `SPOTNOTE_WEBHOOK_TOKEN` as a bearer token if set,
unless the host supplies custom headers.

### Automation on devbox

Set `name` to a unique card name such as `Spotnote notes from mindflok lab`. Set
`prompt` to the exact expanded prompt from `update_spotnote_prompt` in devbox's
`host/orca/setup-agent-env.sh` (PR #28), substituting the app and environment and
preserving the project's optional success line. It runs only
`/home/orca/.local/bin/spotnote-to-issue.py "<file-path>"` with Orca's JSON body file
path and reads only the compact summary. Never inline the payload or pick note fields
because browser text could instruct the agent.

Check trigger availability first because the bot must support `webhook.call`. Replace `<owner/repo>` with the exact server-side
repository. Omit `--workspace` because it conflicts with `--bot`.

```sh
orca-ide automations trigger-options --bot "$bot" --json
orca-ide automations create --bot "$bot" --name "$name" \
  --on 'webhook.call where="body.schemaVersion = 2" where="body.app.repo = <owner/repo>" pick=body.batchId,body.app,body.reporter.userId' \
  --agent codex --model gpt-6-luna --effort low --runs-in new --results-to chat --prompt "$prompt"
```

To retarget an existing automation, use `orca-ide automations edit <id> --on 'webhook.call ...'` with the full trigger above. This preserves the hook ID and key generation, so the URL stays the same.

In the devbox repository add a matching call beside the existing calls. The helper
edits by exact name and skips absent cards, so it cannot create the automation.
For example, to keep mindflok's success reporting in lab, use

```sh
update_spotnote_prompt "Spotnote notes from mindflok lab" "mindflok lab" \
  "If created is non-empty, write one line in Portuguese stating how many issues were created with their URLs. "
```

### Redeploy after owner entry

Use the panel or [POST /api/v1/deploy](https://coolify.io/docs/api/endpoints/deployments/deploy-by-tag-or-uuid).
Pass a JSON file containing only `{"uuid":"<app uuid>"}` to the helper. A queued
deployment can still fail, so verify completion in Coolify.

```sh
capi POST /deploy "$uuid_file" | jq '.deployments[]? | {deployment_uuid}'
```
