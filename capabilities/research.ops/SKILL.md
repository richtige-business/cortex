---
id: research.ops
kind: capability
name: research-ops
description: Evidence-first current-state research workflow. Use when the user wants fresh facts, comparisons, enrichment, or a recommendation built from current public evidence and any supplied local context.
requiresTools: []
requiresIntegrations: [web.search]
source: https://github.com/affaan-m/ECC/tree/main/skills/research-ops
author: affaan-m
imported: 2026-07-24
---

<!-- Adapted for Cortex from the upstream skill named in `source:` above. Licence and attribution: see NOTICE. -->

# Research Ops

Use this when the user asks to research something current, compare options, enrich people or companies, or turn repeated lookups into a monitored workflow.

This is the operator wrapper around this repo's research capabilities. It does not replace them — it tells you which one to reach for and how to report what comes back.

## Capabilities this uses

Two capabilities in this repo do the actual looking-up; this file decides between them:

- **`web-search`** — a single targeted lookup when one current fact is missing. Fast, inline, cites the source URL.
- **`research`** — a full investigation against primary sources (official docs, source code, specs, first-party APIs), written up as a Markdown file with a citation per claim. Use it when the answer needs more than one source, or when the findings should survive the session.

Everything else this workflow needs — comparing options, ranking targets, producing a recommendation — is judgement you apply to the evidence those two return. There is no separate market-research or lead-scoring capability to hand off to; do that reasoning here and show it.

When the result should outlive the session, file it: `/ingest` puts a source into the right brain, and `memory-keeper` stores a durable standalone fact. Say which you did.

## When to Use

- user says "research", "look up", "compare", "who should I talk to", or "what's the latest"
- the answer depends on current public information
- the user already supplied evidence and wants it factored into a fresh recommendation
- the task may be recurring enough that it should become a monitor instead of a one-off lookup

## Guardrails

- do not answer current questions from stale memory when fresh search is cheap
- separate:
  - sourced fact
  - user-provided evidence
  - inference
  - recommendation
- do not spin up a heavyweight research pass if the answer is already in local code or docs

## Workflow

### 1. Start from what the user already gave you

Normalize any supplied material into:

- already-evidenced facts
- needs verification
- open questions

Do not restart the analysis from zero if the user already built part of the model.

### 2. Classify the ask

Choose the right lane before searching:

- quick factual answer
- comparison or decision memo
- lead/enrichment pass
- recurring monitoring candidate

### 3. Take the lightest useful evidence path first

- check the local repo and the brains first — if the answer is already here, stop
- use `web-search` for a single current fact, cited inline
- escalate to `research` when the answer needs multiple primary sources, or when the write-up should be kept
- when the outcome is a recommendation or a ranking, gather the evidence with the two above and then do the comparison yourself, showing the criteria you ranked on

### 4. Report with explicit evidence boundaries

For important claims, say whether they are:

- sourced facts
- user-supplied context
- inference
- recommendation

Freshness-sensitive answers should include concrete dates.

### 5. Decide whether the task should stay manual

If the user is likely to ask the same research question repeatedly, say so explicitly rather than repeating the same manual search forever. This repo's cadence layer is `crons/` — propose a cron entry (see `crons/authoring.md`) that reruns the lookup on a schedule and files the result, and let the user decide.

## Output Format

```text
QUESTION TYPE
- factual / comparison / enrichment / monitoring

EVIDENCE
- sourced facts
- user-provided context

INFERENCE
- what follows from the evidence

RECOMMENDATION
- answer or next move
- whether this should become a monitor
```

## Pitfalls

- do not mix inference into sourced facts without labeling it
- do not ignore user-provided evidence
- do not use a heavy research lane for a question local repo context can answer
- do not give freshness-sensitive answers without dates

## Verification

- important claims are labeled by evidence type
- freshness-sensitive outputs include dates
- the final recommendation matches the actual research mode used
