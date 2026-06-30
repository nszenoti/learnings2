
Let me check the actual ECC repo structure first so the guide is accurate.Good enough. Now I have the full picture. Here's the complete guide:

---

✨ prompt optimized

## Complete Setup Guide — Lean ECC for Solo Dev

### Step 1 — Fetch the right folders

Run the `ecc-rules-fetcher` skill (already in your Claude.ai). Ask it to fetch:

```
skills/code-reviewer, skills/tdd-workflow, skills/session-summary, instincts, hooks
```

This lands everything at `~/.claude/rules/ecc/`.

---

### Step 2 — Final folder structure

After fetching, your `~/.claude/` should look like this:

```
~/.claude/
├── CLAUDE.md                          ← your master config (create this)
├── rules/
│   └── ecc/
│       ├── skills/
│       │   ├── code-reviewer/SKILL.md
│       │   ├── tdd-workflow/SKILL.md
│       │   └── session-summary/SKILL.md
│       ├── instincts/                 ← persistent learning, grows over time
│       └── hooks/                     ← only keep context-write hook
└── memory/                            ← auto-created by hooks at runtime
```

From the hooks folder, **delete everything except** `context-write` (the `.tmp` scratchpad hook). The rest — security hooks, metrics hooks, NanoClaw orchestration — skip.

---

### Step 3 — Create `~/.claude/CLAUDE.md`

This is the most important file. It's what Claude Code reads at session start.

```markdown
# Claude Code Config

## Active Skills
@~/.claude/rules/ecc/skills/code-reviewer/SKILL.md
@~/.claude/rules/ecc/skills/tdd-workflow/SKILL.md
@~/.claude/rules/ecc/skills/session-summary/SKILL.md

## Instincts (Continuous Learning)
@~/.claude/rules/ecc/instincts/

## Workflow
- TDD always: failing test → implement → refactor. No exceptions.
- Before any commit: run code-reviewer checklist mentally.
- End every meaningful session with /session-summary.

## Context Management
- Use .tmp files for intermediate reasoning on tasks >15 min.
- Never hold large context in memory mid-task — write it out.

## MCP / Tools — explicitly disabled
<!-- Add only what you actually use per project via .claude/settings.json -->
```

---

### Step 4 — Disable MCP globally, re-enable per project

In `~/.claude/settings.json` (global):

```json
{
  "mcpServers": {}
}
```

When a specific project needs an MCP, add it in `.claude/settings.json` **inside that project repo** — so it only loads when you're in that directory. Context stays clean everywhere else.

---

### Step 5 — How context engineering actually works after this

**`.tmp` scratchpad** — when the context-write hook is active, Claude writes intermediate reasoning to `.tmp` during long tasks. You'll see files like `.claude-scratch-1234.tmp` appear and disappear. This keeps the active context window lean.

**Instincts / continuous learning** — after each session where you correct Claude or establish a pattern, run `/session-summary`. The hook appends learned patterns back into `instincts/`. Next session, Claude reads those instincts at startup and already knows your preferences. It compounds over time.

**Memory folder** — auto-populated by hooks. Contains session aliases, metrics, project facts. Don't edit manually.

---

### What you're skipping and why

| ECC Component | Why skipped |
|---|---|
| AgentShield / security rules | 102 rules × context cost, overkill for solo |
| NanoClaw orchestration | Multi-agent, you don't need it |
| Cursor / Codex platform files | Wrong platform |
| Metrics hooks | Nice-to-have, not worth context |
| All MCP declarations in CLAUDE.md | Loaded per-project instead |

---

### One-line sanity check

After setup, start a Claude Code session and run:

```
/status
```

It should show 3 skills loaded, instincts loaded, no MCP servers. If MCP servers show up — check your global `settings.json`.

That's it. Lean, persistent, and context-efficient.