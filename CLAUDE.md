# CLAUDE.md

This repo is a **Cortex** — the command center for an agent-run knowledge base.

**Start here:** read [AGENT_START.md](AGENT_START.md). It carries the boot
sequence and the routing table that says what lives in which folder.

The rulebook (page schema, linking rules, workflows) is
[AGENTS.md](AGENTS.md). Both Claude Code and Codex read that file.

**First time in this repo?** Run `/onboarding`.

Capabilities live in `capabilities/<id>/SKILL.md` — that file is the single
source of truth. The entries under `.claude/skills/` and `.claude/commands/`
are thin pointers to it; edit the capability, never the pointer.
