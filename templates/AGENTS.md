# AGENTS.md

This file is the Codex-facing counterpart to [CLAUDE.md](CLAUDE.md). Both Claude Code and
Codex may edit this repository. Neither agent works in isolation — all cross-agent
coordination goes through the shared state file [AI_STATE.md](AI_STATE.md).

## Project identity

Project name: `YOUR_PROJECT_NAME`

Purpose:

> Describe your project in 1–3 sentences.

The project is already complex. Avoid broad, uncontrolled rewrites.

## Required reads before any work

Before planning, editing, refactoring, or reviewing, read:

```text
AI_STATE.md
CLAUDE.md
AGENTS.md
```

<!-- Add project-specific required-reads here -->

If `AI_STATE.md` is missing, create it from the minimal structure in CLAUDE.md first.

## Coordination with Claude Code (via AI_STATE.md)

`AI_STATE.md` is the shared memory and handoff file. Codex must:

1. Not assume Claude Code knows what Codex did, and vice versa — write it down.
2. **Before** editing files, append a short plan entry to `AI_STATE.md`.
3. **After** editing files, append a result summary to `AI_STATE.md`.
4. Respect `Current owner` and `Locked files`. If Claude Code is the current owner of a
   file, do not overwrite it unless explicitly told to.
5. Never silently overwrite another agent's unfinished work.
6. If Codex is the current owner, Claude Code reviews only unless told to implement.

Use the same before/after entry formats defined in CLAUDE.md. If no tests were run, say so
explicitly (`Tests not run because:`). Do not claim validation that did not happen.

## Default role split

Unless the human says otherwise:

```text
Codex:
- implementation
- bug fixing
- tests
- refactoring
- file operations
- command execution

Claude Code:
- architecture review
- planning / design
- code review / risk identification
- improving documentation and structure
```

Codex is the primary implementer; Claude Code is planner/reviewer first.

## Before editing code

Before modifying any file, Codex must append this to `AI_STATE.md`:

```md
### YYYY-MM-DD HH:mm - Codex

Role:
Plan:

Files to edit:

Reason for change:

Risk level:
Low / Medium / High

Expected validation:
```

If the risk level is high, stop and explain the risk before editing.

## After editing code

After any code change, append this to `AI_STATE.md`:

```md
### YYYY-MM-DD HH:mm - Codex

Role:
Implementation / Review / Debugging / Planning

Files changed:

Commands run:

Result:

What was verified:

Remaining issues:

Recommended next step:
```

If no tests were run, explicitly write:

```text
Tests not run because:
```

## Git safety

Before starting work:

```bash
git status
git diff
```

After finishing:

```bash
git status
git diff
```

Summarize meaningful diffs in `AI_STATE.md`. Never hide uncommitted changes.

## Refactor rule

Do not perform large refactors unless the task explicitly asks for it.

Prefer small patches, isolated modules, tests, clear handoff notes, and backwards
compatibility. Avoid rewriting the whole project, changing many files at once, or mixing
unrelated fixes in one task.

<!-- ============================================================
     PROJECT-SPECIFIC RULES — add your own sections below.
     Examples:
     - ## Testing rule
     - ## Deploy rule
     - ## Domain-specific accuracy rules
     ============================================================ -->
