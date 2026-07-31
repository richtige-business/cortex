---
type: index
---

# Capabilities

Skills agents can use. Files stay flat (`<skill>/SKILL.md`); grouped here by
theme. Add one → [[capabilities/authoring|authoring]]. 19 capabilities ship;
two are drafts (see below).

**Link rule for this file:** every capability below links to its real definition,
`[[capabilities/<id>/SKILL|Display Name]]` — the full path from the repo root,
without the `.md`. The short form `[[<id>]]` does not work here: the file is
called `SKILL.md`, so there is nothing named `<id>` to resolve to, and for the
six capabilities with a slash command the name collides with the generated
pointer in `.claude/commands/`. Links elsewhere in the repo use a root-relative
path or a basename that is unique across the repo; `SKILL` is neither.

There is no runtime behind this folder. A capability's `SKILL.md` body **is**
the procedure: a coding agent reads it and carries the steps out with the tools
it already has (reading and writing files in this repo, running commands,
searching the web). `requiresTools` is declarative metadata — it names the kind
of access a capability assumes, not a wiring contract that something resolves
on your behalf.

## Setup & Audit
- [[capabilities/brain-setup/SKILL|Brain Setup]] — `/brain-setup`: create a new knowledge brain
- [[capabilities/cortex-check/SKILL|Cortex Check]] — `/cortex-check`: audit the Cortex layers
- [[capabilities/onboarding/SKILL|Onboarding]] — `/onboarding`: clone-to-working-system boot arc — identity, first brain, connections, agents, verified cold start
- [[capabilities/skill.creator/SKILL|Skill Creator]] — `/skill`: interview + scaffold a new capability (SKILL.md, index entry, `.claude/` pointers)

## Knowledge
- [[capabilities/ingest/SKILL|Ingest]] — `/ingest`: source → brain (+ mandatory index checklist)
- [[capabilities/memory-keeper/SKILL|Memory Keeper]] — save/recall durable facts

## Tool wrappers
_Policies for when/how to use a connected tool — the tools themselves are
registered in [[connections/index|Connections]]._
- [[capabilities/web-search/SKILL|Web Search]] — autonomous web lookup
- [[capabilities/shell-ops/SKILL|Shell Ops]] — allowlisted shell commands

## Drafts — not yet runnable
_Ship as a specification of intended behaviour. Unlike every other capability
here, neither of these can be carried out by reading it: each hands the real work to
a single opaque call (`dream.run`, `bottleneck.build`) whose behaviour cannot be
inferred from the file. Until those steps are written out as instructions, both
stay drafts and neither gets a slash command._
- [[capabilities/dreaming/SKILL|Dreaming]] — nightly self-reflection on session logs → skill/memory proposals for morning review
- [[capabilities/bottleneck-scan/SKILL|Bottleneck Scan]] — turn an automation proposal from the inbox into a running agent (the customer's first win)

## Adapted from upstream repositories (2026-07-24)
Anthropic-format `SKILL.md` skills adapted to Cortex: the method is upstream's,
the frontmatter is mapped to this repo's schema, and the body has been rewritten
where it referred to tools, storage, or products that do not exist here.
`requiresTools` is left empty — these bodies rely on whatever file, shell, and
web access the reading agent already has. Each file's `source:`, `author:` and
`imported:` fields name its origin, and `NOTICE` carries the licence trail.
Licence-cleared imports only, reviewed 2026-07-31 — every file below carries
a permissive licence. `Skill Creator` is no longer part of this set: it now
ships as an original implementation under Setup & Audit above.

### System & meta
- [[capabilities/dreaming.reflect/SKILL|Dreaming / Reflection]] — post-session reflection → durable lessons in `memory/` (hoodini)
- [[capabilities/standup.brief/SKILL|Standup Brief]] — `/standup`: structured standup from local notes (KirKruglov)

### Business & operations
- [[capabilities/research/SKILL|Research]] — investigate against primary sources → markdown (mattpocock)
- [[capabilities/research.ops/SKILL|Research Ops]] — evidence-first current-state research (affaan-m)
- [[capabilities/email.ops/SKILL|Email Ops]] — mailbox triage, drafting, send-safe follow-up (affaan-m)
- [[capabilities/seo.social/SKILL|SEO Social Cards]] — OG/Twitter card audit + generation (Hainrixz)
- [[capabilities/data.analysis/SKILL|Data Analysis]] — spreadsheet insights, charts, reports (claude-office-skills)
- [[capabilities/recruiting.ops/SKILL|Recruiting Ops]] — job specs, sourcing, screening (mkurman)

### Engineering
- [[capabilities/testing.qa/SKILL|Testing & QA]] — unit/integration/E2E workflow (christophacham)
