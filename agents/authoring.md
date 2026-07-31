---
type: guide
---

# Adding an agent

An agent is a single markdown file in `agents/` with YAML frontmatter
defining its model, tools, and persona.

## Steps

1. Create `agents/<agent-id>.md` (kebab-case id).
2. Add the frontmatter (full field list below).
3. Write the body: a `#` heading, the persona, and a short list of model,
   tools, and its memory node.
4. Register it in [[agents/index|index.md]] with a bullet linking the
   new agent.

## Frontmatter fields

The complete set, in the order the existing agents use it. Copy
[[agent-assistant|agent-assistant.md]] as the starting point rather than
writing the block from scratch.

| Field | Required | Notes |
|-------|----------|-------|
| `id` | yes | kebab-case, matches the filename. Must stay stable. |
| `icon` | yes | Lucide icon name (e.g. `Bot`, `Search`). |
| `name` | yes | Display name (e.g. `Assistant`). |
| `color` | yes | Hex with `#`, **always double-quoted**: `color: "#4A90E2"`. Unquoted, YAML reads the `#` as the start of a comment and the field parses as null. |
| `model` | yes | Provider-namespaced, e.g. `openai/gpt-4o`. |
| `toolIds` | yes | Array of tool ids — only what the agent actually needs. |
| `provider` | yes | Bare provider name, e.g. `openai`. |
| `brainRefs` | yes | Array of brain ids; `[]` if none. |
| `createdAt` | yes | Unix epoch **milliseconds** (integer, unquoted). |
| `updatedAt` | yes | Same format; bump it when you edit the agent. |
| `memoryTarget` | yes | `agent` for a private memory node, `shared` for the common one. |
| `systemPrompt` | yes | One-line persona. The body restates it in prose. |

`icon`, `color`, `createdAt` and `updatedAt` are easy to forget because they
carry no meaning for the agent itself — but the shipped agents all have them,
so an agent written without them renders differently from the rest. `color` is
the one that fails silently: quote it, or the value disappears at parse time
while the file still looks correct.

## Teams & councils

Groups of agents live in their own subfolders (see each folder's `index.md`
for the file convention):

- `agents/teams/<team-id>.md` — agents that work a task together
  (`type: team`, `members`, `coordination`).
- `agents/councils/<council-id>.md` — deliberation panels
  (`type: council`, `members`, `decision`).

A group references agents by their stable `id`s; it never redefines them.

### Teams & councils caveat (canonical statement)

**Only the flat `agents/*.md` files describe something an agent can adopt
directly.** Team and council records are structure-first: they declare who is
involved and how the work or the decision is meant to flow, but nothing walks
them for you — an agent runs a team or a council only when a human points it at
the file and asks it to. Treat them as designs you hand over deliberately, not
as behaviour that switches itself on. The teams and councils authoring guides
link here rather than restating this — update it in one place.

## Notes

- `id` must stay stable — other records reference it.
- List only the tools the agent actually needs.
