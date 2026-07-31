---
type: guide
---

# EXPANSIONS — what to add as you grow

Cortex ships lean on purpose. Add structure only when you need it. The goal is a
small, well-run system — not a hoarder's basement.

## What ships (don't remove)

Three root files plus the folders in the routing table:

| Path | Purpose |
|------|---------|
| `AGENT_START.md` | The entry point every agent boots from — and the **authoritative folder map**. |
| `AGENTS.md` | Conventions & operations rulebook (schema, linking, workflows). |
| `cortex.md` | Master index / navigation map of the runtime layer. |
| `EXPANSIONS.md` | This file — what to add as the system grows. |

Every shipped folder (`brains/`, `agents/`, `capabilities/`, `connections/`,
`crons/`, `memory/`, `templates/`) is listed with its purpose and
its authoring guide in the **routing table in [[AGENT_START]]**. That table is
the single source of truth — this file does not repeat it, so it cannot drift
from it.

## What to add as you grow

| Add | When | Why |
|-----|------|-----|
| A knowledge brain in `brains/` | You have a distinct domain worth its own brain | Scoped context that clusters under Cortex |
| `references/<tool>-api.md` | You wire a new API/MCP and learn how it works | Researched once, saved forever |
| A new capability | You catch yourself doing the same multi-step task by hand | Turn the routine into a repeatable skill |
| A cron | A task should happen on a schedule without you | The cadence layer runs it unattended |
| A team or council in `agents/` | Several agents should work one task together, or one answer needs multiple perspectives | Groups are declared, not improvised |
| `code/` for product repos | The company builds or owns software (onboarding asks this) | Companies without their own software never need it |

## What NOT to add

- **Don't dump raw transcripts into a brain.** Interpreted facts only.
- **Don't pre-create folders you don't need yet.** Empty folders are noise.
- **Don't build deep folder-of-folders hierarchies.** Flat with good naming
  beats deep nesting.
- **Don't fork the operating manual.** One `AGENT_START.md` at the Cortex root.

## When is it time to add something?

1. **Is this conceptually new,** or does it fit somewhere that already exists?
2. **Will I touch it 3+ times in the next month?** If not, it's premature.
