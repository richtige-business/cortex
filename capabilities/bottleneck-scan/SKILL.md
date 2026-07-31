---
id: bottleneck.scan
kind: workflow
status: draft
name: Bottleneck Scan
description: Reads automation proposals from the inbox and builds the chosen agent or team.
requiresTools: [bottleneck.list, bottleneck.build]
requiresIntegrations: []
---

> **Draft — not yet runnable.** Every other capability here is executable because its body spells the work out step by step. This one does not: both its load step and its build step are opaque calls, `bottleneck.list` and `bottleneck.build`, whose behaviour cannot be inferred from this file, so an agent reading it cannot carry it out. It ships as a specification of intended behaviour until the steps are written out.

## Purpose

Turn the automation proposals produced by the scan (`agent-specs.json` in the
inbox) into a real, running workspace agent — the customer's "first win".

## Steps

1. Call `bottleneck.list` to load the ranked proposals. If it fails, tell the
   user no proposals are available yet and stop.
2. Present the top proposals **one at a time**, in plain language: the
   bottleneck, what the proposed agent would do, the expected benefit, and its
   readiness (what — if anything — is still missing).
3. Ask the user which one to build (or offer the top-ranked pick).
4. Call `bottleneck.build` with the chosen `proposalId` and `kind`. This step
   asks for confirmation before anything is created.
5. Report the first win: what is now live and how to use it.

## Guardrails

- Never build without the user's explicit choice and the build tool's confirmation.
- If a proposal's readiness says it is not buildable yet, explain honestly what
  is missing (e.g. a connector) instead of trying to build it.
- Present one proposal per turn — do not dump the whole list at once.
