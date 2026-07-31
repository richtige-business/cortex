---
id: memory.keeper
kind: capability
name: Memory Keeper
description: Remembers durable facts and recalls them across turns.
requiresTools: [memory.save, memory.recall]
requiresIntegrations: []
---

## Purpose

Memory Keeper gives the agent durable memory that persists across sessions. Memory is plain markdown under `memory/`: a shared `general/` namespace plus one folder per agent, each anchored by an `index.md` (see `memory/authoring.md`). Saving a fact means writing it there; recalling one means reading or searching those files before you answer.

## When to save

Save a memory when:
- The user states a durable fact (name, preference, business context, decision).
- A workflow produces a result that future sessions should know about.
- The user explicitly asks you to remember something.

Do **not** save transient conversational details or one-off answers that won't matter next week.

## How to use

- **Save:** Write a new entry file into the right namespace — `memory/general/` for facts all agents should know, `memory/<agent-id>/` for agent-specific context. Give it a clear title heading and the fact text, then link it from that namespace's `index.md`. Example: an entry titled "Business description" holding "The business sells SaaS to SMBs in the EU".
- **Recall:** Before answering a question that depends on prior context, read the relevant namespace's `index.md` and search `memory/` for the topic. Ground your answer in what you find there.

## Guardrails

- Prefer concise, standalone facts over verbose prose — a memory entry should be useful out of context.
- For business-wide facts (people, offer, values), use the shared `memory/general/` namespace so all agents benefit.
- Do not save secrets (passwords, tokens) to memory — they belong in a gitignored `*.credentials.local.md` file.
- If a memory is no longer accurate, edit the existing entry rather than letting stale facts accumulate alongside it.
