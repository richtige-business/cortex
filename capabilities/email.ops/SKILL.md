---
id: email.ops
kind: capability
name: email-ops
description: Evidence-based mailbox triage, drafting, and send-verification workflow with safe follow-up on mail already sent. Use when the user wants to organize their inbox, draft or send email through the real mail surface, or prove what happened to a message that was already sent.
requiresTools: []
requiresIntegrations: []
source: https://github.com/affaan-m/ECC/tree/main/docs/ja-JP/skills/email-ops
author: affaan-m
imported: 2026-07-24
---

<!-- Adapted for Cortex from the upstream skill named in `source:` above. Licence and attribution: see NOTICE. -->

# Email Ops

Use this when the real task is mailbox work: triage, drafting, replying, sending, or proving a message landed in Sent.

This is not a generic writing skill. It is an operator workflow around the actual mail surface.

## What this pulls in

There is no separate brand-voice or outreach capability in this repo. Get the equivalents from here:

- **Voice and tone** — read `memory/general/` before drafting anything user-facing. Company identity, the offer, and how the user writes are stored there by `/onboarding` and `memory-keeper`. If nothing is recorded, ask for the tone once and save it as a memory entry rather than guessing every time.
- **Recipient and thread context** — search the relevant brain under `brains/` for the person, company, or project before you write.
- **Fresh external facts a reply depends on** — use `research.ops`, which routes to `web-search` for a single fact and `research` for a real investigation.
- **Capturing the outcome** — `/ingest` files a thread that belongs in a brain; `memory-keeper` stores a durable standalone fact (a decision, a preference, a commitment made).

Billing, investor, and support threads are not separate capabilities here — they are this same workflow with the relevant brain read first.

## When to Use

- user asks to triage inbox or archive low-signal mail
- user wants a draft, reply, or new outbound email
- user wants to know whether a mail was already sent
- the user wants proof of which account, thread, or Sent entry was used

## Guardrails

- draft first unless the user clearly asked for a live send
- never claim a message was sent without a real Sent-folder or client-side confirmation
- do not switch sender accounts casually; choose the account that matches the project and recipient
- do not delete uncertain business mail during cleanup
- this workflow is mailbox-only. If the real task is DM, chat, or text-message work, say so and handle it as its own thing — do not silently apply the mail conventions to a different surface

## Workflow

### 1. Resolve the exact surface

Before acting, settle:

- which mailbox account
- which thread or recipient
- whether the task is triage, draft, reply, or send
- whether the user wants draft-only or live send
- **how you actually reach the mailbox.** Check `connections/index.md` for a registered mail tool and read its `connections/references/<tool>-api.md` for the commands. If no mail connection is registered, this capability can only draft — say that plainly and hand the user the copy rather than pretending a send happened.

### 2. Read the thread before composing

If replying:

- read the existing thread
- identify the last outbound touch
- identify any commitments, deadlines, or unanswered questions

If creating a new outbound:

- identify warmth level
- select the correct channel and sender account
- read `memory/general/` for voice and company context before drafting

### 3. Draft, then verify

For draft-only work:

- produce the final copy
- state sender, recipient, subject, and purpose

For live-send work:

- verify the exact final body first
- send through the chosen mail surface
- confirm the message landed in Sent or the equivalent sent-copy store

### 4. Report exact state

Use exact status words:

- drafted
- approval-pending
- sent
- blocked
- awaiting verification

If the send surface is blocked, preserve the draft and report the exact blocker instead of improvising a second transport without saying so.

## Output Format

```text
MAIL SURFACE
- account
- thread / recipient
- requested action

DRAFT
- subject
- body

STATUS
- drafted / sent / blocked
- proof of Sent when applicable

NEXT STEP
- send
- follow up
- archive / move
```

## Pitfalls

- do not claim send success without a sent-copy check
- do not ignore the thread history and write a contextless reply
- do not mix mailbox work with DM or text-message workflows
- do not expose secrets, auth details, or unnecessary message metadata

## Verification

- the response names the account and thread or recipient
- any send claim includes Sent proof or an explicit client-side confirmation
- the final state is one of drafted / sent / blocked / awaiting verification
