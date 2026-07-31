# Cortex

A Cortex is a command center for an agent-run knowledge base: a folder of
markdown that a coding agent (Claude Code, Codex) reads, follows, and keeps
up to date on your behalf. It has no app, no server, and no build step — the
"runtime" is the agent's own read/write loop over these files. Knowledge lives
in nested "brains" under `brains/`; Cortex itself holds the operating
structure that routes an agent to the right one and tells it how to act once
it's there.

## Quick start

1. Clone this repository.
2. Open the folder in Claude Code or Codex.
3. Run `/onboarding`.

`/onboarding` is the guided, resumable arc that takes a fresh clone to a
working system: it sets up company identity, creates your first knowledge
brain, wires connections, defines agents, and finishes with a verified cold
start — a fresh session that can correctly answer "what is this, and what's
in it?" without any prior context.

If you'd rather look around first, start at [`AGENT_START.md`](AGENT_START.md)
— it is the boot sequence every agent follows and the authoritative map of
what lives where.

## Folder map

This is the routing table from `AGENT_START.md`. If you add or rename a
top-level folder, update it there — this table is a copy, not the source.

| Folder | Holds | Add a new one via |
|--------|-------|-------------------|
| `brains/` | Registry of the knowledge brains under Cortex | `brains/authoring.md` |
| `agents/` | Agent definitions (plus `teams/`, `councils/`) | `agents/authoring.md` |
| `capabilities/` | Executable skills | `capabilities/authoring.md` |
| `connections/` | External systems (MCP, CLIs, APIs) | `connections/authoring.md` |
| `crons/` | Scheduled tasks (cadence) | `crons/authoring.md` |
| `memory/` | Shared + per-agent memory | `memory/authoring.md` |
| `templates/` | Page-type templates (7 files: brain, log, concept, entity, project, source, synthesis) | copy the closest existing template |

A handful of root files carry the rest of the operating manual:
`AGENT_START.md` (entry point + routing table), `AGENTS.md` (conventions and
workflows), `cortex.md` (navigation index), and `EXPANSIONS.md` (what to add
as the system grows, and what not to).

## How capabilities work

Capabilities are the executable skills an agent can use, one per
`capabilities/<id>/SKILL.md`. **That file is the single source of truth.**
There is no loader, no compiler, and no schema validator behind it — a coding
agent opens the file, reads the frontmatter to see what it needs (required
tools, required integrations, whether it has a slash command), and then
follows the markdown body as instructions.

`.claude/skills/` and `.claude/commands/` are generated, regenerable pointer
files that make six of the capabilities resolve as slash commands inside
Claude Code (`/brain-setup`, `/cortex-check`, `/ingest`, `/onboarding`,
`/skill`, `/standup`). Pointer names hyphenate where the capability id uses
dots — `capabilities/data.analysis/` is `.claude/skills/data-analysis/` —
because Claude Code skill names allow only lowercase letters, digits and
hyphens. `AGENTS.md` carries the same capability list for Codex,
which has no separate slash-command mechanism. Edit the capability's
`SKILL.md`, never the pointer — see `capabilities/README.md` for the full
authoring contract, and use the `skill.creator` capability (`/skill`) to
scaffold a new one correctly instead of hand-editing a pointer.

## Credentials

Never commit credentials. The convention is `connections/<tool>.credentials.local.md`
— any filename ending in `.credentials.local.md` is excluded by `.gitignore`
and will not leave your machine. Fill in real keys and tokens only in files
matching that pattern; `/onboarding` and the connections workflow create them
for you with labelled empty fields. This is the detail most customers get
wrong: renaming or restructuring a credentials file so it no longer matches
`*.credentials.local.md` (or `*.credentials.md`, `*.local.md`, `.env*`) puts
it back on the commit path.

## Drafts

Two capabilities ship as drafts and are not wired to a slash command. Every
other capability works because its body spells the procedure out and an agent
can simply do it. These two do not: each hands the real work to a single opaque
call whose behaviour cannot be inferred from the file, so reading it is not
enough to carry it out.

- **`bottleneck-scan`** — its load and build steps are `bottleneck.list` and
  `bottleneck.build`, described only by name. Deliberately left unwired so it
  cannot be invoked and fail.
- **`dreaming`** — same shape, around `dream.run`.

Both ship as specifications of intended behaviour, not working workflows. See
`capabilities/index.md` for the full list of what's live versus draft.
