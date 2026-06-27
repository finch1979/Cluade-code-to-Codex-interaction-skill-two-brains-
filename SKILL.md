# Two Brains — Claude Code + Codex Collaboration Skill

## When to use

Use this skill when setting up a new repository (or an existing one) for
**dual-agent collaboration** between Claude Code and Codex (or any two AI
coding agents that share a filesystem).

## What it does

Installs three governance files at the repo root:

1. **`CLAUDE.md`** — Rules and constraints for Claude Code (planner/reviewer).
2. **`AGENTS.md`** — Rules and constraints for Codex (implementer).
3. **`AI_STATE.md`** — Shared state: current task, current owner, locked files,
   and a structured handoff log.

These files create a coordination protocol so the two agents:
- Know who owns what
- Don't overwrite each other's work
- Log plans before acting and results after acting
- Can resume each other's work from the handoff log

## Setup steps

1. Copy `templates/CLAUDE.md`, `templates/AGENTS.md`, and `templates/AI_STATE.md`
   to the target repo root.
2. Edit the `## Project identity` section in both `CLAUDE.md` and `AGENTS.md`:
   - Set the project name
   - Describe what the project does (1–3 sentences)
   - List any required-reads files specific to your project
3. (Optional) Add domain-specific rule sections — testing, deployment, copyright,
   scientific accuracy, etc.
4. Commit all three files.

## Key rules (both agents)

- **Read `AI_STATE.md` before any work.**
- **Write a plan entry before editing files.**
- **Write a result entry after editing files.**
- **Respect `Current owner` and `Locked files`.**
- **Never silently overwrite another agent's unfinished work.**
- **If no tests were run, say so explicitly.**

## Default role split

| Claude Code (planner/reviewer) | Codex (implementer) |
|-------------------------------|---------------------|
| Architecture review | Implementation |
| Planning / design | Bug fixing |
| Code review | Tests & refactoring |
| Risk identification | File operations |
| Prompt/doc structure | Command execution |

The human can override at any time.

## Risk levels

Before editing, the acting agent declares a risk level:

| Level | Meaning | Action |
|-------|---------|--------|
| Low | Isolated change, easy to revert | Proceed |
| Medium | Touches shared code, needs validation | Proceed with caution |
| High | Rewrites architecture, changes formats, deletes scripts | **Stop and explain before editing** |

## Handoff log format

```md
### YYYY-MM-DD HH:mm - Agent Name

Role: Implementation / Review / Debugging / Planning
Plan: what will be done (before) / Files changed: what was done (after)
Commands run:
Result:
What was verified:
Remaining issues:
Recommended next step:
```

## Files

- `templates/CLAUDE.md` — Claude Code governance template
- `templates/AGENTS.md` — Codex governance template
- `templates/AI_STATE.md` — Shared state template
- `examples/handoff-log.md` — Real handoff log excerpt
