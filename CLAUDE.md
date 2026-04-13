# Memory Bank — Claude Code Guidance

This project is a Memory Bank system adapted for both Cursor 2.0 and Claude Code.

## Slash commands

Commands live in `.claude/commands/`. Invoke with `/<name>`:

- `/van` — Initialize Memory Bank, detect platform, determine complexity
- `/vplan` — Create detailed implementation plan (Level 2–4) *(renamed from `/plan` to avoid confusion with Claude Code's Plan Mode)*
- `/creative` — Structured design exploration for flagged components
- `/build` — Implement planned changes
- `/reflect` — Structured reflection on completed work
- `/archive` — Archive documentation and update Memory Bank

Typical flow: `/van → /vplan → /creative → /build → /reflect → /archive`
(Level 1 tasks skip `/vplan` and `/creative`.)

## Rule files

Shared with the Cursor version — located at `.cursor/rules/isolation_rules/`.
When a command says "Load: .cursor/rules/isolation_rules/<path>.mdc", use the
`Read` tool on that path. Loading is progressive — only load what the command
for the current phase / complexity level requires.

## Memory Bank files

All persistent state lives under `memory-bank/` at the project root:

- `tasks.md` — source of truth for task tracking
- `activeContext.md` — current focus
- `progress.md` — implementation status
- `projectbrief.md` — project foundation
- `creative/` — creative-phase decision docs
- `reflection/` — reflection docs
- `archive/` — archived task docs

Create the directory and files if they do not yet exist (the `/van` command
handles initial setup).

## Notes

- Do not duplicate rules into `.claude/rules/`. Both editors read from
  `.cursor/rules/isolation_rules/` to keep a single source of truth.
- The `/vplan` slash command is unrelated to Claude Code's built-in Plan
  Mode (activated via Shift+Tab / `EnterPlanMode`); it was renamed from
  `/plan` specifically to avoid that confusion. The Cursor version still
  uses `/plan`.
