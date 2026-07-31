---
id: dreaming
kind: capability
status: draft
name: Dreaming
description: Reflects on an agent's own session logs (and connector sources) to update knowledge automatically and propose skill improvements for morning review.
requiresTools: [dream.run]
requiresIntegrations: []
---

> **Draft — not yet runnable.** Every other capability here is executable because its body spells the work out step by step. This one does not: it hands the whole job to a single opaque call, `dream.run`, whose behaviour cannot be inferred from this file, so an agent reading it cannot carry it out. It ships as a specification of intended behaviour until the steps are written out.

## Purpose

Dreaming is the agent's nightly self-improvement loop. It runs `dream.run` to process session logs and connector sources, surface patterns the agent should remember, and propose edits to skills and memory that a human can approve on the next morning review.

## When to use

Invoke this capability after a work session ends, or on a scheduled cadence (e.g. nightly cron). It should not be called during an active conversation — it is a background reflection step.

## Steps

1. Call `dream.run` with the scope of logs to process (defaults to the current agent's session history).
2. The tool reads recent turns, identifies repeated facts, unresolved questions, and skill gaps.
3. It returns a set of proposed memory entries (for `memory.save`) and proposed skill edits (diffs against SKILL.md files).
4. Surface those proposals to the user for approval during the next morning review session.

## Guardrails

- Never apply proposed changes autonomously — always surface them for review.
- Do not call `dream.run` while a user conversation is in progress; queue it for after the session.
