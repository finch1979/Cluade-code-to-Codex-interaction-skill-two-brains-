# Two Brains — Claude Code + Codex Collaboration Skill

A drop-in governance scaffold that lets **Claude Code** and **Codex** (or any two AI coding agents) collaborate on the same repository without stepping on each other.

## The Problem

When two AI agents work in the same codebase:
- They overwrite each other's in-progress work
- They redo work the other already did
- They can't communicate intent or status
- The human becomes the bottleneck for every handoff

## The Solution

Three Markdown files that act as a shared protocol:

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Rules for Claude Code (planner/reviewer role) |
| `AGENTS.md` | Rules for Codex (implementer role) |
| `AI_STATE.md` | Shared memory — current task, owner, locked files, handoff log |

## Quick Start

1. Copy the three template files into your repo root:

```bash
cp templates/CLAUDE.md templates/AGENTS.md templates/AI_STATE.md your-repo/
```

2. Edit the `## Project identity` section in both `CLAUDE.md` and `AGENTS.md` to describe your project.

3. (Optional) Add project-specific rules (e.g., testing, deployment, domain-specific constraints).

4. Start working — both agents will read these files before acting.

## How It Works

### Coordination Loop

```
Human assigns task
    → Agent claims ownership in AI_STATE.md
    → Agent writes plan BEFORE editing
    → Agent writes result AFTER editing
    → Other agent reads AI_STATE.md before touching anything
    → Repeat
```

### Role Split (Default)

| Claude Code | Codex |
|-------------|-------|
| Architecture review | Implementation |
| Planning / design | Bug fixing |
| Code review | Tests |
| Risk identification | Refactoring |
| Prompt/doc structure | File operations |

The human can override this at any time ("Claude Code, implement this directly").

### File Locking

When an agent is actively working on files, they declare locks in `AI_STATE.md`:

```md
## Locked files
`src/auth/**` (Codex, auth refactor task)
```

The other agent must not edit locked files unless explicitly told to.

### Handoff Log

Every action is logged in `AI_STATE.md` with this structure:

```md
### YYYY-MM-DD HH:mm - Agent Name

Role: Implementation / Review / Debugging / Planning
Plan: (before) / Files changed: (after)
Result:
Remaining issues:
Recommended next step:
```

This creates a complete audit trail that either agent (or the human) can read to understand what happened.

## File Reference

```
two-brains-skill/
├── README.md              ← You are here
├── SKILL.md               ← Agent-readable skill definition
├── templates/
│   ├── CLAUDE.md          ← Drop into your repo root
│   ├── AGENTS.md          ← Drop into your repo root
│   └── AI_STATE.md        ← Drop into your repo root (or auto-created)
└── examples/
    └── handoff-log.md     ← Real-world handoff log example
```

## Advanced Usage

### Project-Specific Rules

Add sections to `CLAUDE.md` / `AGENTS.md` for your domain:

- **Testing rules** — "Run `pytest` before committing"
- **Deploy rules** — "Never deploy without human approval"
- **Domain rules** — "Preserve scientific citations" / "Don't break the API contract"
- **Copyright rules** — "All public content must include disclaimers"

### MCP Server Integration

If your project has an MCP server, add rules like:

```md
## MCP Rules
1. Start with read-only tools before anything that writes.
2. Never call `deploy` without explicit human approval.
```

### Multiple Repos

The same skill works across repos. Each repo gets its own `AI_STATE.md` (local state), while `CLAUDE.md` and `AGENTS.md` can share a common base with per-repo extensions.

## Origin

Extracted from the [notebooklm-comfyUI-3d](https://github.com/finch1979/notebooklm-comfyUI-3d) project, where Claude Code and Codex collaboratively build a science-paper-to-3D-animation pipeline. Battle-tested across 13+ paper pages, 50+ handoff entries, and zero destructive overwrites.

## License

MIT
