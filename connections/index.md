---
type: index
---

# Connections

Registry of every tool Cortex can reach — external systems *and* the tools the
reading agent already has. Add a row when you wire a new tool; keep
**Last checked** honest. See [[connections/authoring|how to add a connection]].

| # | Domain | Tool | Mechanism | Auth | Last checked |
|---|--------|------|-----------|------|--------------|
| 1 | Calendar | Google Workspace CLI (`gws`) | script (CLI) | OAuth · not yet authorised | never |
| 2 | Communication (Gmail, Chat, Meet) | Google Workspace CLI (`gws`) | script (CLI) | OAuth · not yet authorised | never |
| 3 | Knowledge / files (Drive, Docs, Sheets, Slides) | Google Workspace CLI (`gws`) | script (CLI) | OAuth · not yet authorised | never |
| 4 | Comms | Slack | mcp | not yet connected | 2026-07-24 |
| 5 | Docs / knowledge | Notion | mcp | not yet connected | 2026-07-24 |
| 6 | Data / tracking | Airtable | mcp | not yet connected | 2026-07-24 |
| 7 | CRM / sales | HubSpot | mcp | not yet connected | 2026-07-24 |
| 8 | CRM / sales | Salesforce | key+ref | not yet connected | 2026-07-24 |
| 9 | Commerce / payments | Stripe | mcp | not yet connected | 2026-07-24 |
| 10 | Commerce / payments | Shopify | mcp | not yet connected | 2026-07-24 |
| 11 | Commerce / payments | Square | key+ref | not yet connected | 2026-07-24 |
| 12 | Commerce / payments | PayPal | mcp | not yet connected | 2026-07-24 |
| 13 | SME scheduling / intake | Calendly | key+ref | not yet connected | 2026-07-24 |
| 14 | SME scheduling / intake | Typeform | key+ref | not yet connected | 2026-07-24 |
| 15 | SME finance | QuickBooks | key+ref | not yet connected | 2026-07-24 |
| 16 | SME marketing | Mailchimp | key+ref | not yet connected | 2026-07-24 |
| 17 | Web grounding | Tavily / Brave / Exa search | key+ref | not yet connected | 2026-07-24 |
| 18 | Dev / code | GitHub | mcp | not yet connected | 2026-07-24 |
| 19 | Dev / issues | Linear | mcp | not yet connected | 2026-07-24 |
| 20 | Dev / issues + wiki | Jira / Confluence (Atlassian) | mcp | not yet connected | 2026-07-24 |
| 21 | Dev / monitoring | Sentry | mcp | not yet connected | 2026-07-24 |
| 22 | Dev / database | Postgres / Supabase | mcp | not yet connected | 2026-07-24 |
| 23 | Dev / browser | Playwright / Chrome DevTools (CDP) | script | not yet connected | 2026-07-24 |
| 24 | Meta-bridge | Zapier (~8000 apps) | mcp | not yet connected | 2026-07-24 |

Rows 4–24 are a prioritized connector shortlist — SME-first, ranked by
cross-ecosystem usage — shipped as a starting catalogue, not as live wiring.
**Google Workspace / Google Cloud are intentionally NOT here as API connectors —
they run via CLI** (rows 1–3 / `gws`, plus `gcloud`). Wire real auth/keys per row
when each connector is implemented. This is a fresh clone: nothing above is
connected yet — every row is a next step, not a live integration.

One tool, whole Workspace surface → see [[gws-cli-api|references/gws-cli-api.md]]
for auth, services, and command patterns.

**Mechanism options:** `built-in` (the reading agent already has it — file
read/write, shell, web search; no wiring, listed for discoverability) · `mcp` ·
`script` · `key+ref` (`.env` key + `references/<tool>-api.md`) · `export` ·
`not yet connected`.
