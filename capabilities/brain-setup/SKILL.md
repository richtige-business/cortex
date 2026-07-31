---
id: brain.setup
kind: workflow
name: Brain Setup
description: Guided interview that creates your first knowledge brain and fills its context.
slashCommand: /brain-setup
requiresTools: [brain.writeDocument, memory.save]
requiresIntegrations: []
---

## Purpose

Create the user's first knowledge brain and populate its context through a short
guided interview, then register it under Cortex. Success test: after this runs,
a fresh session can answer "what is this brain about, and what's in it?" cold.

## When to use

- The user is starting fresh and Cortex has no brains registered yet.
- The user wants to spin up a new domain brain and set up its context.

## Steps

1. Explain this creates a knowledge brain and takes about five minutes.
2. Ask **one question at a time** — never dump them all at once:
   - "What is this brain about?" (the domain / purpose)
   - "What are the key entities, people, or concepts in it?"
   - "What sources feed it?" (docs, links, systems)
   - "What's the current priority for this brain?"
3. After each answer, write the fact into shared memory straight away — a short
   standalone entry under `memory/general/` (see `memory/authoring.md`).
4. Create the brain under `brains/`, following `brains/authoring.md`:
   - the folder `brains/<name>-brain/`
   - its anchor `brains/<name>-brain/<name>-brain.md` — frontmatter `type: brain`,
     a `#` heading, and a Navigation Map (purpose, key nodes, open questions),
     started from `templates/brain-template.md`
   - a `log.md` from `templates/log-template.md`

   **Do not write an `AGENT_START.md` inside the brain.** There is exactly one
   `AGENT_START.md`, at the Cortex root, and it is the only entry point
   (`EXPANSIONS.md`: "Don't fork the operating manual"). Anything a future agent
   needs to know about working *in this brain* — what it owns, what it does not,
   what to link — belongs in the anchor's Navigation Map and its "Role In The
   Big Brain" section, which the template already provides.
5. Register the brain under Cortex: add a bullet linking it in
   `brains/index.md` (or `index.local.md` if it should
   stay private). The linked name must match the brain's folder name.
6. Confirm the brain is created and now clusters under Cortex in the graph.

## Guardrails

- One question per turn — wait for the answer before asking the next.
- Write each fact to memory as it arrives, not all at the end.
- Don't invent content; capture what the user actually says, mark gaps as Open
  Questions in the brain's navigation map.
