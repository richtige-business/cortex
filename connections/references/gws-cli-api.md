---
type: reference
tags: [connection, google-workspace, cli]
tool: gws
status: not yet connected
last_checked: never
---

# Google Workspace CLI (`gws`) — reference

Researched once, saved forever. How agents reach Google Workspace (Gmail,
Calendar, Drive, Docs, Sheets, …) from the shell.

## What it is

`gws` — the open-source Google Workspace CLI (`github.com/googleworkspace/cli`,
"not an officially supported Google product"). One binary that fronts the whole
Workspace REST surface. Install it with Homebrew (`brew install
googleworkspace-cli`) or from the project's releases; it lands on your `PATH` as
`gws`. Mechanism: **CLI / `shell.run`** — call it via a shell tool; it returns
JSON.

## Auth (one-time setup)

- Method: **OAuth2**. You supply your own Google Cloud project
  (`<your-gcp-project-id>`) and authorise your own Workspace account
  (`<your-workspace-account>`).
- Run `gws auth login` once and grant the scopes you need (gmail, calendar,
  drive, sheets, docs, …).
- Credentials are stored encrypted in the OS **keyring** + `~/.config/gws/`
  (`client_secret.json`, `credentials.enc`), including a **refresh token**, so
  callers never handle tokens themselves.
- Check state with `gws auth status`; re-run `gws auth login` only if it reports
  invalid.
- **Ensure PATH:** if `gws` isn't found, add its install directory to `PATH`
  (e.g. `export PATH="$HOME/.local/bin:$PATH"`).

## Usage pattern

```
gws <service> <resource> [sub-resource] <method> [flags]
```

Key flags: `--params '<JSON>'` (query params) · `--json '<JSON>'` (request body,
POST/PATCH/PUT) · `--format json|table|yaml|csv` · `--page-all` (auto-paginate,
NDJSON) · `--upload <PATH>` · `--output <PATH>` (binary). Introspect any method:
`gws schema <service.resource.method> [--resolve-refs]`.

## Services

`drive` · `sheets` · `gmail` · `calendar` · `docs` · `slides` · `tasks` ·
`people` · `chat` · `classroom` · `forms` · `keep` · `meet` · `admin-reports`
(`reports`) · `events` · `script` · `workflow` (`wf`) · `modelarmor`.

## Common commands (verified pattern)

```bash
# who am I (auth smoke test)
gws people people get --params '{"resourceName":"people/me","personFields":"emailAddresses,names"}'

# upcoming calendar events
gws calendar events list --params '{"calendarId":"primary","maxResults":10,"orderBy":"startTime","singleEvents":true}'

# recent unread mail (metadata)
gws gmail users messages list --params '{"userId":"me","q":"is:unread","maxResults":10}'

# read one message
gws gmail users messages get --params '{"userId":"me","id":"<MSG_ID>"}'

# list drive files
gws drive files list --params '{"pageSize":10,"q":"trashed=false"}'

# read a sheet range
gws sheets spreadsheets values get --params '{"spreadsheetId":"<ID>","range":"Sheet1!A1:D20"}'

# discover a method's exact params
gws schema gmail.users.messages.list
```

## Notes / gotchas

- `userId` is `"me"` for the authenticated user.
- Params are **JSON strings**, single-quote them in the shell.
- Prefer `gws schema <method>` over guessing param names.
- Sending mail / writing docs uses `--json` with the request body — check the
  schema first.
- Everything runs as the account you authorised; scope is that user's Workspace
  data.
