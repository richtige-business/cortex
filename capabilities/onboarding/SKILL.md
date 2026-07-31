---
id: onboarding
kind: workflow
name: Onboarding
description: Take a fresh Cortex from cloned repo to working system — company identity, first brain, connections, agents, and a verified cold start. Use on first run, or to resume a setup that was interrupted.
slashCommand: /onboarding
requiresTools: []
requiresIntegrations: []
---

# Onboarding

Bring a fresh Cortex to life. Six steps, roughly twenty minutes, resumable at
any point.

## Success test

When this is done, a **new session that has read nothing** can answer, cold:
what company is this, which brains exist, which connections are configured,
and which agents are defined. If it cannot, onboarding is not finished.

## Before you start

Read `memory/onboarding-state.md`. If it exists, resume at the first step not
marked `done` and tell the user where you are picking up. If it does not
exist, create it with all six steps marked `todo` and start at step 1.

After **every** completed step, update that file. The user must be able to
close the session and come back.

## Guardrails

- **One question per turn.** Never dump a questionnaire.
- **Check before you create.** Every step is idempotent: if the file, row, or
  registration already exists, update it instead of adding a duplicate.
- **Never invent facts.** What the user did not say becomes an Open Question in
  the relevant file.
- **Secrets never go in a normal file.** Credentials belong in
  `connections/<tool>.credentials.local.md`, which `.gitignore` excludes.
- **Flat agents only.** Do not create anything under `agents/teams/` or
  `agents/councils/` — those are declared but not executable
  (see `agents/authoring.md`).

## Step 1 — Orient

Tell the user, in three sentences: Cortex is the command center; knowledge
lives in brains that cluster under it; every agent boots from `AGENT_START.md`.
Then show the routing table from `AGENT_START.md` and ask if they want to read
anything before starting.

## Step 2 — Identity

Ask, one at a time: what is the company called, what does it do, who works in
it. Write a company overview brain as a flat file `brains/<company>-brain.md`
using `templates/brain-template.md` — frontmatter `type: brain`, an `#`
heading, and a Navigation Map. Register it in `brains/index.md`.

Everything the user did not answer becomes an Open Question in that file.

## Step 3 — First knowledge brain

Hand off to `/brain-setup`, which runs the guided interview and creates the
brain's folder, anchor, and log. When it returns, confirm the new brain is
registered in `brains/index.md` and that its folder name matches its anchor
filename.

There is one `AGENT_START.md` and it stays at the Cortex root — brains do not
get their own. What a future agent needs to know about a brain lives in that
brain's anchor.

## Step 4 — Connections

Ask which external systems they actually use today — not everything they might
use one day. For each one, add a row to the table in `connections/index.md`
(domain, tool, mechanism, auth, last checked).

**Teach the split here, explicitly.** Say it out loud:

> The registry row is public and goes in the repo. The secret goes in
> `connections/<tool>.credentials.local.md`, which `.gitignore` keeps out of
> git. Never paste a key into `connections/index.md`.

Create the `.credentials.local.md` file with labelled empty fields and let the
user fill it in themselves. Do not ask them to read a key out to you.

## Step 5 — Agents

Ask what recurring work they want an agent to own. For each, create
`agents/<agent-id>.md` following the field table in `agents/authoring.md` —
all twelve fields, including `icon`, a double-quoted `color` (e.g.
`color: "#4A90E2"` — unquoted, YAML swallows the `#` as a comment), and
`createdAt`/`updatedAt` as unquoted epoch milliseconds. Copy
`agents/agent-assistant.md` as the starting point rather than writing the
block from scratch.

Register each in `agents/index.md`. Give each agent a memory node at
`memory/<agent-id>/index.md`.

## Step 6 — Verify

Run `/cortex-check`. Then run the success test for real: state what a cold
session would find — company, brains, connections, agents — and check each
claim against the actual files. Report anything that does not hold as an Open
Question rather than smoothing it over.

Mark all six steps `done` in `memory/onboarding-state.md` and tell the user
what to do next: `/ingest` to bring in source material, `/brain-setup` to add
another brain.
