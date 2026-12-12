# Spotnote traps

- **Status always says `{"enabled":false}`**: signed-out requests to `/api/spotnote/status`
  always get that result. Check the response in the user's signed-in browser on the target
  origin without copying cookies. In cvone, `getUser` also requires verified email, app access
  and acceptance of the current privacy version. Complete those steps first.
- **Widget appears in beta but never in lab**: authenticated status checks the signed-in
  email's enabled flag for that project in this instance's `spotnote_enabled_users`.
  A positive count may refer to someone else. Each environment has a separate
  `spotnote-data` volume. Have the owner enable the email here and reload the page.
- **Enabled users disappear after restart**: an unset `SPOTNOTE_DB_PATH` triggers a warning
  and an in-memory database. Set a file path on the writable persistent mount, redeploy
  and enable the users again.
- **The worker also has webhook settings**: the running environment can include more than
  the service's explicit Compose entries. Check Coolify's runtime injection and any shared
  env files. Limit webhook credentials to the web service because the worker only needs
  the project and database for erasure.
- **Coolify saved the variable but the container still sees it empty**: the running container
  predates the change or Compose omitted the variable. Coolify hides values. Check the
  redacted runtime result, fix the mapping if needed and redeploy the correct app.
- **Deploy says “This endpoint has changed to a POST request.”**: GET no longer starts a
  deployment. Use POST with the app UUID as in the command reference.
- **Lab isolation looks like a webhook outage**: the lab reaches `hooks.orca.dev` over
  its normal internet route outside the tailnet. Probe the host root from the app.
  A 404 confirms reachability only. Keep the tailnet isolation intact.
- **Widget works but notes fail**: status checks user access independently of delivery.
  Check the notes request's HTTP status. A 503 can mean missing webhook configuration or
  unavailable storage, 502 an upstream failure and 504 a timeout. Check runtime settings
  and the hook's last call without opening the payload.
- **Orca received the call but no issue appeared**: the converter checks the schema and
  repository independently of Orca's filters. On devbox as `orca`, run
  `grep -n schemaVersion ~/.local/bin/spotnote-to-issue.py` to confirm the installed
  converter accepts v2. If it still rejects v2,
  [devbox PR #29](https://github.com/fonchaves/devbox/pull/29) has yet to merge or
  the server has yet to sync the fix. Check the merge and sync status, then verify the
  repository against both the filter and the allowlist. Never put note text in a prompt.
- **A retry stays pending**: the converter claims each note ID per repository before
  creating an issue. A failed or timed-out create may still have succeeded. Check for
  the issue and, if absent after ten minutes, have the owner resend the same note ID.
  Only another delivery reconciles a stale claim. A fresh ID risks a duplicate.
