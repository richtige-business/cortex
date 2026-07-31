---
id: shell.ops
kind: capability
name: Shell Ops
description: Runs allowlisted shell commands in the sandbox.
requiresTools: [shell.run]
requiresIntegrations: [shell]
---

## Purpose

Shell Ops executes allowlisted shell commands in the configured sandbox environment. Use it for file operations, script execution, build tasks, and other command-line work that the agent is explicitly permitted to perform.

## When to use

Reach for the shell when:
- The user asks to run a script, build a project, move files, or execute a CLI tool.
- A workflow step requires a deterministic shell operation (e.g. `npm run build`, `git status`).
- No higher-level approach exists for the required operation.

Requires shell access to be available to you and the command to appear on the allowlist recorded in `connections/index.md`.

## Steps

1. Confirm the command is within the scope of the user's request.
2. Check that the command is allowlisted — do not attempt commands that are not explicitly permitted.
3. Run the exact command string with your own shell tool, unmodified.
4. Return the stdout/stderr output to the user, noting any non-zero exit codes.
5. If the command fails, diagnose from the error output before retrying or escalating.

## Guardrails

- Never run destructive commands (`rm -rf`, `DROP TABLE`, etc.) without explicit user confirmation.
- Stick to the allowlist — if a needed command is missing, tell the user rather than improvising.
- Do not chain multiple risky commands into one invocation; break them into verifiable steps.
- Always surface the full exit code and stderr when a command fails.
