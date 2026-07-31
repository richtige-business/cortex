---
id: brain.ingest
kind: workflow
name: Ingest
description: Ingest a source into the right brain — raw-first, then structured notes, then the mandatory index update checklist.
slashCommand: /ingest
requiresTools: [brain.writeDocument, brain.search]
requiresIntegrations: []
---

## Purpose

Turn a source (text, doc, transcript, decision) into durable brain knowledge
**without letting the indexes go stale**. The content work is only half the
job — the checklist at the end is mandatory.

## Steps

1. **Raw first.** Write the unprocessed source to `raw/<domain>/` verbatim
   *before* interpreting any of it. Raw files are immutable once written —
   never edit one afterwards. Nothing enforces this for you; the order is the
   discipline.
2. **Identify the owning brain** (check `brains/index.md` if
   unsure). One owner; other brains get cross-links, not copies.
3. **Structured note.** Create a `source` note in the owning brain linking back
   via `raw_source`. Extract durable claims, entities, concepts, contradictions,
   and open questions into their pages (see `templates/`).
4. **Wiki-link** every concept/entity the source mentions; every new concept
   cites at least one source.
5. **Post-ingest checklist (MANDATORY — from `AGENTS.md`):**
   - Owning brain: anchor's Navigation Map still accurate? Append its `log.md`.
   - Brains level: brain set changed → update `brains/index.md`;
     vault-wide picture changed → `brains/log.md`.
   - Cortex level: new connection → connections registry (+ reference doc);
     new capability/agent/cron → its hub; structure moved → `AGENT_START`
     routing table + AGENTS.md structure note.
   - Cross-brain: touched another brain's domain → cross-link both directions.
6. **Report** what was ingested, which indexes were updated, and any open
   questions raised.

## Guardrails

- Never skip step 5 — an ingest that leaves indexes stale is incomplete.
- Never edit `raw/` files; never invent facts; contradictions get recorded, not
  smoothed.
