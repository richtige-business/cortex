---
type: guide
---

# Adding a team

A team is a named group of agents that works one task together — e.g. a
research pipeline (researcher → writer → reviewer). The team file declares who
is in it and how work flows between them; it never redefines the agents.

## Steps

1. Create `agents/teams/<team-id>.md` (kebab-case id).
2. Add frontmatter: `id`, `type: team`, `name`, `members: [<agent-id>, …]`
   (stable agent ids from `agents/`), `coordination: pipeline | parallel | lead`.
3. Write the body: a `#` heading, the shared goal, one bullet per member with
   its role in the flow, and (for `pipeline`) the hand-off order; for `lead`,
   name the lead agent that delegates and merges.
4. Register it in [[agents/teams/index|index.md]] with a bullet linking the
   new team.

## Notes

- Members must exist as flat `agents/<agent-id>.md` files first.
- Keep teams small and purpose-bound — one team per recurring task shape, not
  one mega-team per department.
- Nothing runs a team on its own — see the **Teams & councils caveat** in
  [[agents/authoring|agents/authoring.md]].
