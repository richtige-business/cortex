---
id: cortex.check
kind: workflow
name: Cortex Check
description: Audits your Cortex layers and reports the concrete next gap to close.
slashCommand: /cortex-check
requiresTools: [brain.search, brain.writeDocument]
requiresIntegrations: []
---

## Purpose

Assess how complete the user's Cortex is, layer by layer, and report the single
concrete next action for each gap. Each layer builds on the one below, so a
missing lower layer caps everything above it.

## When to use

- The user wants to know "what should I set up next?"
- Periodically, to catch layers that have gone stale or empty.

## Layers (check bottom-up)

1. **Brains** — Are any knowledge brains registered in
   `brains/index.md`? Binary test: a fresh session can describe
   at least one brain. Gap action: run `/brain-setup`.
2. **Connections** — Does `connections/index.md` have any row
   beyond `not yet connected`? Gap action: wire one (see the connections
   authoring guide).
3. **Capabilities** — Is any capability beyond the seed present and usable? Gap
   action: add one (see the capabilities authoring guide).
4. **Crons** — Is any scheduled task defined and enabled in `crons/`? Gap
   action: add one (see the crons authoring guide).

## Steps

1. Read the registry files named above — `brains/index.md` (plus
   `brains/index.local.md` if present), `connections/index.md`,
   `capabilities/index.md`, `crons/` — and check each layer's test. Search
   inside a brain only if the registry row alone does not settle the answer.
2. Score the result out of 4 and name the highest layer that is fully in place.
3. For each missing layer, give the one concrete next action (above).
4. Write the result to `cortex-check-report.md` in the repository root.

## Output

A short report: the score (e.g. `2 / 4`), the highest layer reached, and one
actionable next step per gap. Keep it concrete — the user should know exactly
what to do next.
