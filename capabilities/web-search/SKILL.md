---
id: web.search
kind: capability
name: Web Search
description: Can decide on its own to search the web when current or factual information is missing.
requiresTools: [web.search]
requiresIntegrations: []
---

## Purpose

Web Search lets the agent autonomously decide to search the web when current or factual information is missing from its training data or the Brain. The agent does not need explicit user instruction — it should proactively reach for its own web search tool whenever an answer would benefit from live information.

## When to use

Search the web when:
- The question involves events, prices, releases, or news after the training cutoff.
- The user asks for something that may have changed (a person's current role, a product's current price, a company's current status).
- A claim in the conversation needs fact-checking against a live source.

Do **not** search the web for questions well-answered from training data or the Brain — unnecessary searches slow responses.

## Steps

1. Formulate a concise, targeted search query (avoid filler words; include key terms and dates if relevant).
2. Run the query with whichever web search tool you have available.
3. Assess the top results for relevance and recency.
4. If the first results are insufficient, refine the query and search again (max 3 attempts).
5. Synthesise the findings into the answer, citing the source URL for key facts.

## Guardrails

- Always cite the source URL when using web-sourced facts.
- Flag when results are thin, contradictory, or from low-credibility sources.
- Do not present web search results as definitive — indicate when information may change.
- For deeper, multi-source research tasks, use the `research` capability instead.
