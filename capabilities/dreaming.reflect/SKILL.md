---
id: dreaming.reflect
kind: capability
name: self-improve
description: Turn a finished session into durable lessons — summarise the task, record what worked and what did not, and propose memory entries and skill edits for review.
requiresTools: []
requiresIntegrations: []
source: https://github.com/hoodini/logan-cli/tree/main/crates/codegen/xai-grok-shell/skills/self-improve
author: hoodini
imported: 2026-07-24
---

<!-- Adapted for Cortex from the upstream skill named in `source:` above. Licence and attribution: see NOTICE. -->

# Reflection — turn a session into durable lessons

## Goal

Turn the current session (or the last completed task) into durable lessons so
future sessions start smarter - without retraining model weights.

## Steps

1. **Summarize the task** - user goal, constraints, final outcome (success /
   partial / fail).
2. **What worked** - concrete tactics, commands, files, tool sequences that
   helped. Prefer reproducible steps.
3. **What failed** - dead ends, bad assumptions, wasted paths. Be specific.
4. **Durable lessons** - 3-7 bullets that would help on a *similar* future task.
5. **User prefs observed** - any style or process preferences the user showed.
6. **Persist to `memory/`** - this repo's memory is plain markdown, so writing
   it is the whole mechanism (see `memory/authoring.md` and the `memory-keeper`
   capability):
   - Durable lessons and observed preferences that any agent should have go in
     the shared namespace: one short entry file under `memory/general/`, linked
     from `memory/general/index.md`.
   - Lessons that only apply to one agent go under `memory/<agent-id>/`, linked
     from that namespace's `index.md`.
   - Write one standalone fact per entry. Read the namespace `index.md` first so
     you update an existing entry instead of duplicating it.
   - Before writing anything high-value or opinionated about the user, show the
     entry and ask them to confirm it.
7. If the session belongs to a brain's work, also append a one-paragraph entry
   to that brain's `log.md` in the format given in `AGENTS.md`.

## Output format

```markdown
## Self-improve report

### Outcome
...

### What worked
- ...

### What failed
- ...

### Lessons (durable)
- ...

### User preferences noticed
- ...

### Written to memory
- namespace / entry file path, or "not written - awaiting confirmation"
```

## Rules

- Do **not** invent failures. Only use evidence from this session.
- Prefer short, searchable lesson lines over essays.
- Never store secrets, API keys, or private tokens in a memory entry - they
  belong in a gitignored `*.credentials.local.md` file.
- Writing rule for the output of this capability: plain hyphen `-` only, no
  em or en dashes.
