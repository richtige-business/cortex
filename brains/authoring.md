---
type: guide
---

# Adding a knowledge brain to Brains

Brains is the home of the knowledge brains — they live physically here as
`brains/<name>-brain/` folders, each anchored by a `<name>-brain.md`
file, clustered around Cortex.

**One documented exception:** an *overview brain* — the single big-picture brain
for your organisation or your whole vault — may be a bare flat file at
`brains/<name>-brain.md` with no folder of its own. It holds only the
cross-cutting picture and an index of the domain brains, so it writes to the
shared `brains/log.md` rather than keeping a private log. There is at most one
of these; do not create folder-less brains for anything else.

> If you rename the organisation the overview brain describes, keep the original
> filename and change the display text in its links — filenames are what keep
> wiki-links stable.

## How to add a brain

1. Create the folder `brains/<name>-brain/` with its anchor file
   `<name>-brain.md` (frontmatter `type: brain`, a `#` heading, a Navigation
   Map). Start from [[templates/brain-template|brain-template]].
2. Register it in [[brains/index|index.md]] with a bullet linking the
   brain (the linked name must match the anchor).
3. Add the brain's own content: `concepts/`, `entities/`, `sources/`,
   `syntheses/`, and a `log.md` (see [[templates/log-template|log-template]]),
   following the existing brains as the pattern.

## Sub-brains (a brain inside a brain)

A folder inside an existing brain that holds its own name-matching anchor
(`<name>-brain/<name>-brain.md`) is a nested sub-brain, and nesting recurses —
e.g. `<parent>-brain/<child>-brain/`. Scaffold it like a brain (anchor +
`concepts/ entities/ sources/ syntheses/` + `log.md`) and link it from the
parent brain's Navigation Map. Folders named `raw/`, `code/`, or `docs/` are
never treated as sub-brains.

## Private vs. shared

- Brains to share: register in `index.md`.
- Personal brains not to be committed: register in `index.local.md`
  (gitignore it). Cortex merges both.

## Notes

- Cross-brain links use plain `[[name]]` wiki-links (resolved by basename), so
  brains stay reachable no matter how deep they sit.
- Keep raw source material in `brains/raw/`, not inside a brain — brains
  hold interpreted knowledge, not dumps.
