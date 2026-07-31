---
type: guide
---

# Adding a council

A council is a deliberation panel: several agents give independent perspectives
on one question, then a decision rule merges them. Use one when a single
agent's view is not trustworthy enough — reviews, go/no-go decisions, quality
gates. The council file declares the seats and the rule; it never redefines
the agents.

## Steps

1. Create `agents/councils/<council-id>.md` (kebab-case id).
2. Add frontmatter: `id`, `type: council`, `name`,
   `members: [<agent-id>, …]` (stable agent ids from `agents/`),
   `decision: majority | consensus | advisory`.
3. Write the body: a `#` heading, the question scope (what this council rules
   on), one bullet per seat with its lens (e.g. correctness, cost, user
   impact), and what happens on a tie or failed consensus.
4. Register it in [[agents/councils/index|index.md]] with a bullet linking
   the new council.

## Notes

- Seats should have *different* lenses — three identical reviewers add noise,
  not signal.
- `advisory` means the output is input for a human decision, not a verdict.
- Nothing convenes a council on its own — see the **Teams & councils caveat** in
  [[agents/authoring|agents/authoring.md]].
