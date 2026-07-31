---
id: skill.creator
kind: workflow
name: Skill Creator
description: Interview the user for a new capability's shape, then scaffold its SKILL.md, index entry, and Claude Code pointers from this repo's own conventions.
slashCommand: /skill
requiresTools: []
requiresIntegrations: []
---

## Purpose

Turn "I want an agent that does X" into a fully wired Cortex capability: a
`capabilities/<id>/SKILL.md` that follows this repo's schema, an entry in
`capabilities/index.md`, and the pointer files that make it resolve inside
Claude Code. Use this whenever the user wants to add, reshape, or retire a
capability — never hand-edit a pointer to get there.

## When to use

- The user asks for a new skill, workflow, or slash command.
- An existing capability's frontmatter or body needs to change.
- Something under `.claude/skills/` or `.claude/commands/` looks stale or
  missing — the fix is always to regenerate it from the capability, never to
  patch the pointer directly.

## Before you start: check, don't duplicate

Read `capabilities/index.md` and list `capabilities/`. If a capability with
the same id, or an obvious near-duplicate name, already exists, you are
editing it, not creating a new one. Re-running this workflow against the
same request must converge on one capability, never spawn a second.

## Steps

1. **Interview, one question at a time.** Never present a checklist; wait
   for each answer before asking the next:
   - "What should this capability be called, and what does it do in one
     sentence?" — becomes `name` and `description`.
   - "Does it run as a background instinct the agent applies on its own, or
     as something the user explicitly invokes?" — decides `kind`:
     `capability` (the default, an automaton) or `workflow` (gets a
     `slashCommand`).
   - If `workflow`: "What should the slash command be called?" — becomes
     `slashCommand`.
   - "What access does it assume — files, shell, the web, a connected
     service?" — becomes `requiresTools`; read the guardrail below before
     writing anything down here.
   - "Does it depend on an external integration being connected?" —
     becomes `requiresIntegrations`.

2. **Pick a stable id.** Dot notation for grouping (e.g. `research.brief`,
   `email.ops`), no spaces, and never reused from a retired capability.
   `capabilities/README.md` has the full field contract if anything here is
   ambiguous — `id` and `name` are the only two required fields; every
   other field has a documented default.

3. **Write `capabilities/<id>/SKILL.md`.** Frontmatter first, fenced by
   `---`, then a body of real `## ` sections — at minimum `## Purpose` and
   `## Steps`; add `## When to use` and `## Guardrails` for anything with
   real edge cases. A body with no authored sections is treated as absent
   at runtime, so never ship a frontmatter-only stub.

4. **Register it in `capabilities/index.md`.** Add one bullet under the
   theme section it fits best — id, display name, slash command if any, a
   one-line description. Open a new theme heading only if none of the
   existing ones fit.

5. **Regenerate the pointers — never hand-write them.** Look at
   `.claude/skills/ingest/SKILL.md` and `.claude/commands/ingest.md` for the
   current shape a pointer takes: a small `name`/`description` frontmatter
   card plus one line telling the agent to read and execute the real
   capability file. Regenerating produces:
   - `.claude/skills/<pointer-name>/SKILL.md`, for every capability.
   - `.claude/commands/<slashCommand>.md`, only when `kind: workflow` **and**
     `status` is not `draft`.

   **Deriving `<pointer-name>`: take the capability's folder name and replace
   every `.` with `-`** — `capabilities/data.analysis/` becomes
   `.claude/skills/data-analysis/`, and that same hyphenated string is the
   pointer's `name:` field. Claude Code skill names are lowercase letters,
   digits and hyphens; a dotted directory is very likely rejected, which would
   make the capability invisible. The capability folder keeps its dot notation
   — the pointer body still reads
   `capabilities/data.analysis/SKILL.md`. Adapting the id to the host's naming
   rules is exactly what the pointer layer is for.

   `capabilities/<id>/SKILL.md` stays the single source of truth. Everything
   under `.claude/` is a thin, disposable pointer to it. If you ever catch
   yourself editing a file under `.claude/skills/` or `.claude/commands/`
   directly, stop — fix the capability and regenerate instead.

6. **Draft capabilities stay unwired.** Test the body by reading it as if you
   were the executing agent. If some step hands the real work to an opaque
   call whose behaviour cannot be inferred from the file, the body is not
   executable: set `status: draft` in its frontmatter and skip the command
   pointer entirely — even when a `slashCommand` is declared. Ship it as a
   specification of intended behaviour, not a dead command.

7. **Report back**: the id, where its `SKILL.md` lives, whether it received
   a slash command, and the exact line added to `capabilities/index.md`.

## Guardrails

- **One question per turn.** Interviewing the user is a conversation, not a
  form dump.
- **Check before you create.** Re-running this workflow against the same
  request must update the existing capability, never fork a duplicate.
- **`requiresTools` is metadata, not wiring.** Nothing resolves those ids for
  you; they tell a reader what kind of access the capability assumes. So the
  body must never lean on one — spell out what to do (write this file, run
  this command, search for this), and let the id stay a declaration.
- **Never edit a pointer.** `.claude/skills/**` and `.claude/commands/**`
  are generated output. Fix the capability and regenerate; hand-edits get
  silently overwritten the next time the generator runs.
