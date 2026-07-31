---
type: agent-start
tags: [cortex, agent, start]
status: active
---
# Agent Start — Cortex

Cortex is the command center of this Big Brain. **Start here.** Cortex is the
runtime source of truth; the knowledge lives in the knowledge brains nested under
it. Find the right brain, work inside it, and keep Cortex's structure intact.

## Start sequence

1. Read [[cortex|the Cortex index]] — the map of the runtime layer.
2. Read [[AGENTS|AGENTS.md]] — the conventions & operations rulebook (schema,
   linking rules, workflows).
3. Read [[brains/index|Brains]] to see which knowledge brains exist. If none are
   registered yet, run `/brain-setup` to create the first one.
4. Route into the target brain (under [[brains/index|brains/]]) and read its
   own `<brain>.md` navigation map before editing there. If an overview brain
   exists, it holds the big-picture map across the other brains.
5. Before creating a file in any Cortex folder, read that folder's
   `authoring.md`.

## Routing table

**This table is the single authority for what lives where.** `cortex.md` and
[[EXPANSIONS]] point here instead of repeating the list — if you add or rename a
folder, update it *here*.

| Folder | Holds | Add a new one via |
|--------|-------|-------------------|
| `brains/` | Registry of the knowledge brains under Cortex | `brains/authoring.md` |
| `agents/` | Agent definitions (plus `teams/`, `councils/`) | `agents/authoring.md` |
| `capabilities/` | Executable skills | `capabilities/authoring.md` |
| `connections/` | External systems (MCP, CLIs, APIs) | `connections/authoring.md` |
| `crons/` | Scheduled tasks (cadence) | `crons/authoring.md` |
| `memory/` | Shared + per-agent memory | `memory/authoring.md` |
| `templates/` | Page-type templates (7 files: brain, log, concept, entity, project, source, synthesis) | copy the closest existing template |

## Operating rules

- Cortex is the command center; knowledge belongs in the knowledge brains, not in
  Cortex itself.
- Each knowledge brain is self-governing — respect its own start/map/log.
- Never invent facts. Mark uncertainty as Open Questions in the relevant brain.
- Preserve wiki-links and each folder's authoring convention.
- **After every ingest or structural change, run the post-ingest checklist in
  [[AGENTS|AGENTS.md]]** — owning brain's anchor+log, brains level, cortex
  level, cross-brain links. Indexes lie unless you update them. (`/ingest`
  walks it.)
- Grow the structure only when you need it — see [[EXPANSIONS]].
