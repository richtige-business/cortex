# Cortex Capabilities

Capabilities are executable skills that define agent behaviors and tool access. Each capability lives as a `SKILL.md` file inside its own subdirectory. There is no app or build step behind this folder — the "runtime" is a coding agent (Claude Code, Codex) reading a capability's `SKILL.md` and following it as instructions.

## Folder Layout

```
capabilities/
├── README.md                    # This file (documentation only, not a capability)
├── index.md                     # Human-readable index, grouped by theme (not a capability)
├── authoring.md                 # Short "how to add one" guide (not a capability)
├── memory-keeper/
│   └── SKILL.md                 # Capability definition
├── shell-ops/
│   └── SKILL.md
└── [other-capabilities]/
    └── SKILL.md
```

**Key rule:** every capability is a `capabilities/<id>/SKILL.md` file, one subdirectory per capability. Plain files that sit directly under `capabilities/` (`README.md`, `index.md`, `authoring.md`) are documentation for humans, not capabilities themselves — an agent looking for what it can do reads the `SKILL.md` files, and lists them for the user in `index.md` and `AGENTS.md`.

## SKILL.md File Format

Each capability is defined in a single `capabilities/<id>/SKILL.md` file. The file has two parts:

### 1. Frontmatter (YAML)

Frontmatter fields are the contract a capability presents to whichever agent reads it: a stable id, a display name, what it needs before it can run, and (for workflows) the slash command that triggers it. There is no schema validator behind this table — it is a convention the agent follows when it reads the file, and the one `skill.creator` (`/skill`) uses when it scaffolds a new capability for you. Keep new capabilities consistent with it so they read the same way as the ones shipped here:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Stable capability ID (e.g., `memory.keeper`, `research.brief`). Used to reference the capability from `index.md`, `AGENTS.md`, and the `.claude/` pointer files. |
| `name` | string | Yes | Display name for UI and prompts (e.g., "Memory Keeper"). |
| `description` | string | Yes | One-line summary of what the capability does. |
| `kind` | `capability` \| `workflow` | No | Skill type. Default: `capability`. Workflows have slash commands; capabilities are automaton. |
| `slashCommand` | string | No | Slash command trigger (e.g., `/brain-setup`, `/cortex-check`). Only for `kind: workflow`. |
| `requiresTools` | array of strings | No | Declarative metadata: tool IDs naming the kind of access this capability assumes (e.g., `memory.save`, `brain.writeDocument`). Nothing resolves them — they tell a reader what the capability needs, while the body says what to actually do. Default: `[]`. |
| `requiresIntegrations` | array of strings | No | Integration/connection names that must be authenticated (e.g., `tavily`, `shell`). Default: `[]`. |

### 2. Body (Markdown)

The body is the **executable skill definition** — markdown with structured sections that a coding agent reads and follows when the capability is invoked. This is the "authored content" layer.

**Rule:** The body contains executable instructions and guidance, typically with `## ` section headers (e.g., `## When to use`, `## How it works`, `## Configuration`).

- If the body contains real `## ` sections with content, an agent should treat it as the authored skill body and follow it.
- If a capability ships with only frontmatter and no real body sections, an agent should fall back to the frontmatter `description` as the only guidance available — there is no other definition to draw on.

The body is **authoritative**: editing it changes what the agent actually does when it runs this capability. There is no compiled or cached copy anywhere else — the file on disk is the behavior.

## Example SKILL.md

Below is a complete example showing the expected format:

```markdown
---
id: memory.keeper
kind: capability
name: Memory Keeper
description: Remembers durable facts and recalls them across turns.
requiresTools: [memory.save, memory.recall]
requiresIntegrations: []
---

# Memory Keeper

Remembers durable facts and recalls them across turns.

## When to use

- Save important facts, user preferences, or context you want to recall later.
- Recall facts at the start of a new session without re-asking.

## How it works

1. Persist a fact by writing a short entry under `memory/general/` and linking it from that namespace's `index.md`.
2. Recall by reading that `index.md` and searching `memory/` for the topic.
3. Because memory is files in the repo, it persists across agent sessions and users.

## Example

Save: "User prefers async updates over sync meetings."
Recall: Later sessions retrieve "async updates" when relevant.
```

Another example with integrations:

```markdown
---
id: research.brief
kind: capability
name: Research Brief
description: Searches the web and distils findings into a decision brief in the Brain.
requiresTools: [mcp.tavily.search, brain.writeDocument]
requiresIntegrations: [tavily]
---

# Research Brief

Searches the web and distils findings into a decision brief in the Brain.

## When to use

- You need current web data to answer a question.
- A decision requires diverse sources and credibility checks.

## How it works

1. Run the query with your web search tool.
2. Parse results and cross-reference sources.
3. Write the synthesis into the owning brain as a `synthesis` note.

## Best practices

- Start with 3–5 sources, not 30.
- Cite all claims with source URLs.
- Flag conflicts or outdated data.
```

## Field Conventions

There is no schema validator or loader enforcing these — nothing will fail to
"load" if you get a field wrong, because nothing loads capabilities except an
agent reading the file. Getting the contract right just means the next agent
(and the next customer) can trust the frontmatter without reading the whole
body first:

- **id** and **name** are required in practice: every shipped capability has
  both, and an agent asked to reference a capability by id needs one to exist.
- **kind** defaults to `capability` if omitted; set `kind: workflow` when the
  capability is meant to be triggered directly (typically via a slash
  command) rather than invoked automatically when relevant.
- **requiresTools** and **requiresIntegrations** default to empty arrays —
  write `[]` explicitly rather than omitting the field, so a reader can tell
  "needs nothing" apart from "not documented yet".
- Write valid YAML. `requiresTools: [a, b]` and `requiresIntegrations: [x, y]`
  are plain YAML lists of strings — no special parsing happens to them beyond
  that; an agent reads them as-is to know what it needs before running the
  capability.

## Pointer names: dots here, hyphens under `.claude/`

Cortex ids use dot notation deliberately — it is how the catalogue namespaces
itself, and other files reference capabilities by that id. Claude Code skill
names do not allow it: they are lowercase letters, digits and hyphens, and a
dotted directory under `.claude/skills/` is very likely rejected, which would
make the capability invisible.

So the two layers name things differently, and the pointer layer is where the
adapting happens:

| Layer | Name | Example |
|-------|------|---------|
| Capability (source of truth) | keeps its dots | `capabilities/data.analysis/SKILL.md` |
| Claude Code pointer | every `.` becomes `-` | `.claude/skills/data-analysis/SKILL.md`, `name: data-analysis` |

The pointer body still points back at the dotted path. Apply the same rule to
your own capabilities — `skill.creator` (`/skill`) does it for you when it
regenerates the pointers, which is another reason never to hand-write one.

## Notes for Authoring

- **IDs are stable:** Choose IDs that won't change. Use dot notation for grouping (e.g., `brain.setup`, `cortex.check`).
- **Descriptions are concise:** One line, capturing the essence. Use the body for detail.
- **Tools and integrations are explicit:** List only the tools and integrations actually needed.
- **Body is the source of truth:** When runtime behavior changes, edit the body, not the frontmatter.
