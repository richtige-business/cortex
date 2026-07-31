# AGENTS.md — Conventions & Operations

The **rulebook** for working in this Brain: page schema, linking rules, and
workflows. This is not the entry point — boot via [[AGENT_START]] (routing +
start sequence); come here for the *how*.

> Structure note: the repository root *is* the Cortex (the command center) —
> paths in this repo are written relative to it. Knowledge brains sit in
> `brains/<name>-brain/`; vault-wide config lives in the root alongside this
> file; `raw/` is a non-brain subtree.

## Conventions (the schema)

- **Language:** English.
- **Page types** (see `templates/`): `entity`, `source`, `concept`,
  `synthesis`, `project`. Use `status: seed` for stubs awaiting facts.
- **Frontmatter:** `type, status, priority, created, last_updated, created_by,
  updated_by, tags, sources, related` (+ type-specific fields). Stamp actors as
  `agent:<agent-id>` or `user:<your-handle>`.
- **Linking:** `[[wiki-links]]` for durable relationships only. Every `source`
  links the concepts/entities it mentions; every `concept` cites ≥1 source.
  Write a link one of two ways: a path from the repo root without the `.md`
  (`[[brains/index]]`), or a bare filename that is unique across the repo
  (`[[AGENTS]]`). Never use `../` — a page can move or nest, and relative hops
  break when it does. A capability is `[[capabilities/<id>/SKILL|Name]]`: its
  file is `SKILL.md`, so the bare id resolves to nothing (or, for the six with
  slash commands, to the generated pointer in `.claude/commands/`).
- Keep important nodes reachable from a brain anchor or a real hub page. Do not
  create per-folder `README.md`/index files automatically.
- **Internal/private wiki:** this vault may hold credentials — keep them in
  `*.credentials.local.md` (gitignored) and never push to a public remote.
- Mark uncertainty as `open_questions`; record contradictions explicitly instead
  of smoothing them. Where a source uses outdated names for something, flag it as
  an open question — don't silently rewrite source meaning.
- **`raw/` is immutable.** Structured notes link back to their raw file via the
  `raw_source` field. Code repos are referenced, not vendored.

## Workflows

- **Ingest:** read the source → save it under `raw/` first → link the structured
  note back via `raw_source` → extract durable claims/entities/concepts/
  contradictions/open-questions → update the owning brain → **run the
  post-ingest checklist (below)**. The `/ingest` capability walks these steps
  and enforces raw-first.
- **Query:** search the relevant brain first; cite pages and sources; file
  durable synthesis back into the brain when it will be useful later.
- **Lint:** find orphans, broken links, stale claims/naming, contradictions,
  missing concept pages, weak source coverage; record findings in the brain's
  `log.md`.

### Post-ingest checklist (MANDATORY after every ingest/structural change)

Indexes lie unless you update them. After the content work, check each level:

1. **Owning brain:** anchor (`<name>-brain.md`) Navigation Map still accurate?
   New core nodes/hubs/open questions listed? Append the brain's `log.md`.
2. **Brains level:** did the *set* of brains change (new/renamed/retired brain)?
   → update [[brains/index]]. Did the vault-wide picture change? → update
   `brains/log.md`.
3. **Cortex level:** new connection → [[connections/index]] registry row (+
   `references/<tool>-api.md`). New capability/agent/cron → its hub file. New
   folder or moved structure → [[AGENT_START]] routing table + this file's
   structure note.
4. **Cross-brain links:** if the ingest touches another brain's domain, add the
   cross-link in both directions (or an open question if unclear).

## Log format (append-only, one `log.md` per brain)

```markdown
### [YYYY-MM-DD] type | short title
- Summary: one sentence
- Files touched: [[page1]], [[page2]]
- Sources: citations if applicable
- Decisions: what was decided
- Open questions: unresolved items
```

## Capabilities

Every capability is a `capabilities/<id>/SKILL.md`. That file is the single
source of truth — read it and execute it as written, using the tools you
already have. Nothing loads or resolves these files for you; the body is the
procedure and `requiresTools` is declarative metadata. Entries marked *(draft)*
describe intended behaviour but cannot be executed by reading them: each hands
the real work to an opaque call whose behaviour the file never defines.

The *What it does* column is each capability's `description` frontmatter field,
trimmed to its leading sentence where the full text is too long for a table —
never cut mid-word. Read the capability file for the complete description.

| Capability | Trigger | What it does |
|---|---|---|
| `bottleneck-scan` | — (draft) | Reads automation proposals from the inbox and builds the chosen agent or team. |
| `brain-setup` | /brain-setup | Guided interview that creates your first knowledge brain and fills its context. |
| `cortex-check` | /cortex-check | Audits your Cortex layers and reports the concrete next gap to close. |
| `data.analysis` | — | Analyze spreadsheet data, generate insights, create visualizations, and build reports from Excel/CSV data. |
| `dreaming` | — (draft) | Reflects on an agent's own session logs (and connector sources) to update knowledge automatically and propose skill improvements for morning review. |
| `dreaming.reflect` | — | Turn a finished session into durable lessons — summarise the task, record what worked and what did not, and propose memory entries and skill edits for review. |
| `email.ops` | — | Evidence-based mailbox triage, drafting, and send-verification workflow with safe follow-up on mail already sent. |
| `ingest` | /ingest | Ingest a source into the right brain — raw-first, then structured notes, then the mandatory index update checklist. |
| `memory-keeper` | — | Remembers durable facts and recalls them across turns. |
| `onboarding` | /onboarding | Take a fresh Cortex from cloned repo to working system — company identity, first brain, connections, agents, and a verified cold start. |
| `recruiting.ops` | — | Recruiting operations playbook covering job description writing, sourcing strategy, screening rubrics, interview loop design, offer management, and pipeline metrics. |
| `research` | — | Investigate a question against high-trust primary sources and capture the findings as a Markdown file in the repo. |
| `research.ops` | — | Evidence-first current-state research workflow — fresh facts, comparisons, enrichment, or a recommendation built from current public evidence. |
| `seo.social` | — | Audit and generate Open Graph and Twitter/X social-card tags for a page, then inject a complete card block inferred from the page. |
| `shell-ops` | — | Runs allowlisted shell commands in the sandbox. |
| `skill.creator` | /skill | Interview the user for a new capability's shape, then scaffold its SKILL.md, index entry, and Claude Code pointers from this repo's own conventions. |
| `standup.brief` | /standup | Compile local notes, tasks, and project files into a structured standup brief — no connectors required. |
| `testing.qa` | — | Comprehensive testing and QA workflow covering unit testing, integration testing, E2E testing, browser automation, and quality assurance. |
| `web-search` | — | Can decide on its own to search the web when current or factual information is missing. |
