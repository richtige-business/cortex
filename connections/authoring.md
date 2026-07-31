---
type: guide
---

# Adding a connection

A connection is an external system Cortex can reach — an MCP server, a CLI, or a
raw API. Connections are tracked as rows in [[connections/index|the registry]].

## Steps

1. Pick a **mechanism**: `built-in` (the reading agent already has it — no
   wiring, listed for discoverability) · `mcp` (MCP server) · `script`
   (Python/Bash hitting an API) · `key+ref` (`.env` key +
   `references/<tool>-api.md`) · `export` (CSV/JSON dump).
2. Add a row to `index.md`: Domain, Tool, Mechanism, Auth, Last
   checked.
3. For `key+ref` (or any API you researched), save `references/<tool>-api.md`
   with endpoints, auth flow, and common queries — researched once, saved
   forever.

## Worked examples

- **Google Workspace CLI** — `script`/`key+ref`: install, authenticate once,
  call from a `scripts/` wrapper; note the auth flow in `references/`.
- **Notion** — `mcp`: point at the Notion MCP server; record token needs in Auth.
- **A REST API** — `key+ref`: key in `.env`, endpoints in `references/`.

## Notes

- Keep the registry honest: update **Last checked** when you re-verify a tool.
