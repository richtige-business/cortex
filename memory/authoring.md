---
type: guide
---

# How memory works

Memory is durable state agents save and recall across sessions. It is organized
into namespaces: a shared **general** namespace plus one node per agent.

## Structure

```
memory/
├── index.md          # index/anchor
├── general/
│   └── index.md      # shared memory node
└── <agent-id>/
    ├── index.md      # that agent's private memory node (anchor)
    └── <entry-id>.md # individual entries, written by agents at runtime
```

Every namespace anchor is called `index.md` — `general/`, `agent-assistant/`
and `agent-researcher/` all follow this, and `memory/index.md` links them as
`<namespace>/index`.

## Adding a memory namespace

1. Create `memory/<namespace>/` with an `index.md` anchor.
2. Link it from [[memory/index|index.md]] as `[[memory/<namespace>/index|…]]`.
3. Agents read and write these files directly at runtime; an agent's
   `memoryTarget` frontmatter decides which namespace it writes to.

## Notes

- Don't hand-author individual memory entries — agents write them at runtime.
  Author the namespace anchor, not the contents.
- Keep durable, interpreted facts — not raw transcripts.
