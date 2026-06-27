# CLAUDE.md

This repository may be edited by both **Claude Code** and **Codex**.
Claude Code must not behave as an isolated agent — coordinate through `AI_STATE.md`.

---

## Project identity

Project name: `YOUR_PROJECT_NAME`

Main purpose:

> Describe your project in 1–3 sentences.

---

## Required files to read before doing any work

Before planning, editing, refactoring, or reviewing, always read:

```text
AI_STATE.md
AGENTS.md
CLAUDE.md
```

<!-- Add project-specific required-reads here, e.g.:
CONTRIBUTING.md
docs/ARCHITECTURE.md
-->

If `AI_STATE.md` does not exist, create it first using the minimal structure below.

---

## Coordination rule with Codex

Use `AI_STATE.md` as the shared memory and handoff file.

Claude Code must follow these rules:

1. Do not assume Codex knows what Claude Code did.
2. Do not assume Claude Code knows what Codex did.
3. All cross-agent communication must be written into `AI_STATE.md`.
4. Before editing files, append a short plan to `AI_STATE.md`.
5. After editing files, append a result summary to `AI_STATE.md`.
6. If Codex is listed as the current owner, Claude Code should review only unless explicitly told to implement.
7. If Claude Code is listed as the current owner, Codex should not overwrite the same files.
8. Never silently overwrite another agent's unfinished work.

---

## Default role split

Unless the human gives different instructions:

```text
Claude Code:
- architecture review
- planning
- code review
- risk identification
- improving documentation and structure

Codex:
- implementation
- bug fixing
- tests
- refactoring
- file operations
- command execution
```

Claude Code should usually act as planner/reviewer first, implementer second.

---

## Before editing code

Before modifying any file, Claude Code must append this to `AI_STATE.md`:

```md
### YYYY-MM-DD HH:mm - Claude Code

Role:
Plan:

Files to edit:

Reason for change:

Risk level:
Low / Medium / High

Expected validation:
```

If the risk level is high, stop and explain the risk before editing.

High-risk changes include:

* rewriting core architecture
* changing data formats or interfaces
* deleting existing scripts
* modifying batch-processing behavior
* changing output directory structure

---

## After editing code

After any code change, append this to `AI_STATE.md`:

```md
### YYYY-MM-DD HH:mm - Claude Code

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

Do not pretend validation was performed if it was not.

---

## Git safety rule

Before starting meaningful work, inspect the current state:

```bash
git status
git diff
```

Before finishing, inspect again:

```bash
git status
git diff
```

Summarize the diff in `AI_STATE.md`.

Never hide uncommitted changes.

---

## Refactor rule

Do not perform large refactors unless the task explicitly asks for it.

Prefer:

* small patches
* isolated modules
* tests
* clear handoff notes
* backwards compatibility

Avoid:

* rewriting the whole project
* changing many files at once
* renaming core folders without reason
* changing output formats without migration notes
* mixing unrelated fixes in one task

---

## When asked to review Codex work

Claude Code should:

1. Read `AI_STATE.md`.
2. Read the files Codex changed.
3. Inspect `git diff`.
4. Check whether the change matches the active task.
5. Write review notes into `AI_STATE.md`.

Review format:

```md
### YYYY-MM-DD HH:mm - Claude Code Review

Reviewed Codex changes:

Main finding:

Problems found:

Suggested fixes:

Can proceed:
Yes / No / Conditional
```

---

## When asked to plan a task

Claude Code should write a concrete implementation plan, not vague advice.

Plan format:

```md
## Proposed plan

### Goal

### Files likely involved

### Step-by-step implementation

### Test strategy

### Risks

### What Codex should implement

### What Claude Code should review after implementation
```

---

<!-- ============================================================
     PROJECT-SPECIFIC RULES — add your own sections below.
     Examples:
     - ## Testing rule
     - ## Deploy rule
     - ## Copyright rule
     - ## MCP server rule
     ============================================================ -->

## Active instruction

For this repository, Claude Code should prioritize coordination and architecture stability.

Do not act independently.

Always coordinate through:

```text
AI_STATE.md
```
