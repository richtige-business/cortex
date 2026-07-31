---
type: guide
---

# Adding a scheduled task (cron)

Crons are the **cadence** layer: work that happens on a schedule without you
starting it. Each cron is a markdown file in `crons/`.

## Steps

1. Create `crons/<cron-id>.md`.
2. Add frontmatter: `id`, `title`, `enabled: true`, `schedule` (cron
   expression, e.g. `"0 7 * * *"`), `agent` (agent id / capability to run).
3. Describe in the body what the task does and where its output lands (a brain
   document, a memory entry, a connection).
4. Register it in [[crons/index|index.md]] with a bullet linking the task.

## Notes

- Start with the lowest cadence that is useful; a task that runs too often is
  noise.
- `enabled: false` keeps a task defined but dormant.
