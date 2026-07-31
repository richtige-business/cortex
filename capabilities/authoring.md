---
type: guide
---

# Adding a capability (skill)

A capability is an executable skill agents can use. Each lives in its own
subdirectory with a `SKILL.md` file. See `README.md` in this folder for the full
field reference.

## Steps

1. Create `capabilities/<capability-id>/SKILL.md`.
2. Add frontmatter: `id` (dotted, e.g. `web.search`), `kind`
   (`capability` or `workflow`), `name`, `description`, `requiresTools: [...]`,
   `requiresIntegrations: [...]`.
3. Write the body with real `## ` sections (`## Purpose`, `## When to use`,
   `## How it works`) — the body defines runtime behavior.
4. Register it in [[capabilities/index|index.md]] with a bullet
   linking the new capability.

## Skills vs. tools

Capabilities are **skills** — procedural knowledge about when and how to act.
**Tools** live in `connections/` (the registry) and in the skill's
`requiresTools`/`requiresIntegrations` frontmatter — that covers external
systems (mechanism `mcp`/`script`/`key+ref`) *and* the reading agent's own
built-in tools (mechanism `built-in`: file read/write, shell, web search, …).
The two never mix folders: if you're wiring or documenting a tool, add a
connection row; if you're teaching agents to use one, add a capability (a
thin "tool wrapper" skill like web-search is still a skill — it holds the
usage policy, not the tool).

## Notes

- A capability is any subdirectory here that contains a `SKILL.md`. Plain files
  at this level (`README.md`, `authoring.md`, `index.md`) are documentation for
  humans, not capabilities.
- Use `kind: workflow` + `slashCommand: /name` for user-triggered skills.

## Organization

Skill files stay **flat** (`capabilities/<skill>/SKILL.md`) — one directory
level, so an agent can see the whole catalogue in a single listing. Group them
for humans in `index.md` under `##` theme headings (Setup & Audit / Knowledge /
Tool wrappers), and let the dotted ids namespace (`web.search`, `brain.setup`,
…). Only switch to physical thematic subfolders
(`capabilities/<theme>/<skill>/SKILL.md`) once the set grows past ~30 skills —
below that the extra level costs every reader a directory walk and buys nothing.
