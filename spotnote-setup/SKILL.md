---
name: spotnote-setup
description: >-
  Wire @fonchaves/spotnote into one project's devbox beta or lab instance, or diagnose a missing
  widget or notes that never reach GitHub. Use for "enable Spotnote in cvone beta",
  "Spotnote isn't showing in the lab", "notes don't arrive" in a Spotnote context, or
  "set up the Spotnote webhook for mindflok lab". Excludes changes to the Spotnote package
  itself and general webhook work.
---

# Spotnote setup

Identify the project, GitHub repository, bot, target Coolify app and host (devbox for beta,
lab node for lab). Each instance has its own SQLite volume, automation and webhook URL.
Both file issues in the same repository. The lab is the least trusted node and must never
hold the beta key.

**Owner only.** Orca's CLI never prints a webhook URL or key. Never ask for, accept, write,
reconstruct or repeat one. It grants access to the webhook. The owner transfers it directly
from Orca to Coolify and confirms completion without sharing the value.

## Diagnose first, read-only

Follow [commands](references/commands.md) in order. Mark unavailable checks as unknown so
missing access cannot be mistaken for missing configuration.

1. Check which Spotnote variables are set in the running app and worker, without values.
2. Count enabled users for the effective project in this instance's SQLite database.
3. Check reachability of the Orca host from the app container.
4. On devbox, check the automation, bot, filters, enabled state and last call. Confirm
   both the webhook filter and the installed converter require `schemaVersion: 2` because
   they validate the payload independently.
5. Compare the last successful Coolify deployment with the variable's `updated_at`.

Use [traps](references/traps.md) to interpret failures and check status in the signed-in
session. For diagnosis alone, report the evidence and next fix. Sending a note creates
a real issue when delivery works.

## Set up one environment

1. **Agent** — Check the host widget, route and session adapter. Wire the target Compose
   services and persistent volume as in [commands](references/commands.md) so restarts
   preserve access and the worker can erase account data.
2. **Agent** — Verify the repository allowlist and schema support. Reuse this instance's
   automation or create one on the project's devbox bot and register its exact name in
   devbox's `update_spotnote_prompt` calls. Only the deterministic converter may read the
   payload file. Keep untrusted browser text out of the LLM prompt.
3. **Owner** — On that automation's card in Orca choose **Copy URL** and paste directly
   into **SPOTNOTE_WEBHOOK_URL** in the target Coolify app. Save it for runtime.
4. **Agent** — Once saved, redeploy that app within the authorized scope. Wait for success
   and repeat the runtime checks because saving settings leaves existing containers unchanged.
5. **Owner** — Sign in as admin on that instance, open `/api/spotnote/admin` and enable
   the intended email. Reload as that user and verify status and the widget. Report delivery
   separately from visibility, including any checks still outstanding.
