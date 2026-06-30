
# Claude Code Cheatsheet

---

## Installation & Auth

```bash
npm install -g @anthropic-ai/claude-code
cd my-project
claude                  # launch + authenticate
claude update           # update to latest
```

---

## Core CLI Commands

```bash
claude                          # start interactive session
claude "explain this project"   # start with prompt
claude -p "query"               # one-shot, no session
claude -c                       # continue last session
claude -r "session-id" "query"  # resume specific session
cat file.txt | claude -p "fix"  # pipe content in
claude update                   # update CLI
claude mcp                      # manage MCP servers
```

---

## Essential Flags

```bash
--model sonnet / opus / haiku   # set model
--continue / -c                 # resume last session
--resume / -r <id>              # resume by ID
--print / -p                    # non-interactive output
--output-format json            # json / text / stream-json
--max-turns 3                   # limit agentic turns
--add-dir ../lib ../shared      # add extra directories
--allowedTools "Read,Bash,Grep" # whitelist tools
--disallowedTools "Edit"        # blacklist tools
--append-system-prompt "..."    # add to system prompt
--system-prompt "..."           # replace system prompt
--permission-mode plan          # plan / auto-edit / auto
--verbose                       # full debug output
--dangerously-skip-permissions  # ⚠️ CI/CD only
--ide                           # connect to VS Code
--agents '{"name":{...}}'       # define subagents inline
--mcp-config ./mcp.json         # load MCP from file
```

---

## Slash Commands (in-session)

```
/init          generate CLAUDE.md from project structure
/help          show all available commands
/clear         wipe conversation context (hard reset)
/compact       summarise context to save tokens
/compact <msg> focused compact — e.g. /compact keep API changes
/memory        open & edit memory files
/context       visualise context window usage
/cost          show token usage + session cost
/status        system status check
/doctor        diagnose installation issues
/review        request code review
/checkpoint    save current session state
/rewind        restore to a previous checkpoint
/rename <name> name the current session
/resume        pick from recent sessions
/config        open configuration
/mcp           manage MCP connections
```

---

## Keyboard Shortcuts

```
Ctrl + C        cancel / interrupt current operation
Ctrl + D        exit Claude Code
Shift + Enter   new line in multi-line input
↑ / ↓           navigate prompt history
Esc + Esc       open rewind / checkpoint menu
Tab             autocomplete paths and commands
```

---

## In-Prompt Special Syntax

```
@src/auth/login.ts      reference a specific file
@src/components/        reference a directory
!npm test               run shell command directly (saves tokens)
!git log --oneline -10  any shell command with !
# remember that we use pnpm    save to memory mid-session
$ARGUMENTS              use in skill files for arguments
```

---

## CLAUDE.md — The Constitution

```markdown
# project-name

## Stack
- Node 20, TypeScript strict, React 18
- pnpm (never npm or yarn)

## Commands
- Dev:  `pnpm dev`
- Test: `pnpm test`
- Types:`pnpm typecheck`

## Conventions
- 2-space indent, single quotes
- async/await over .then()
- Zod for all input validation
- Never edit .env files

## Architecture
See @docs/architecture.md
Follow @src/features/auth/ as pattern

## Compaction rule
When compacting, preserve: modified files + test commands
```

---

## docs/workflow.md — The Living Notebook

```markdown
# Workflow — project-name

## Current Goal
Implement OAuth 2.0 with token refresh

## Tasks
- [x] Token model + migration
- [x] /auth/refresh endpoint
- [ ] Token rotation logic
- [ ] Unit tests for token service

## Decisions Made
- httpOnly cookies over headers — client security requirement
- Refresh tokens expire in 30 days

## Patterns Established
- All auth errors return 401 + error code

## Lessons / Gotchas
- Redis required for API test suite

## Session Log
2025-01-15: Created token model, refresh endpoint
2025-01-16: Fixed cookie SameSite issue
```

**Load it:** `"Continue from @docs/workflow.md"`  
**Update it:** `"Update workflow.md with today's decisions"`

---

## Memory Hierarchy

|File|Who writes|Loads|
|---|---|---|
|`~/.claude/CLAUDE.md`|You|Every session, all projects|
|`./CLAUDE.md`|You|Every session in this repo|
|`./CLAUDE.local.md`|You|Every session, gitignored|
|`./src/api/CLAUDE.md`|You|On demand when dir is read|
|`~/.claude/projects/<repo>/memory/`|Claude|First 200 lines auto-load|
|`./docs/workflow.md`|Both|On demand via @docs/workflow.md|

---

## Context Management

```
/cost             check token usage anytime
/context          visualise what's filling the window
/compact          summarise when context is heavy (>50k tokens)
/clear            hard reset — switch tasks, fix bad context
Esc + Esc         rewind to any checkpoint
```

**Rule of thumb:**

- Same task, heavy context → `/compact`
- Switching topics → `/clear`
- Claude wrong twice → `Esc + Esc` rewind, retry with better prompt

---

## Session Workflow

```bash
# Start
cd my-project && claude
"Continue from @docs/workflow.md"

# During (every 30–45 min)
/cost                    # check token burn
!npm test                # run tests without conversation overhead

# Switching tasks
/clear                   # wipe context, CLAUDE.md still loads

# End of session
"Update workflow.md with today's decisions and check off completed tasks"
git add -A && git commit -m "end of day"
/rename feature-auth     # name session for easy resuming
```

---

## Subagents — Context Multiplier

```
# Delegate research (runs in separate 200k context window)
"Use a subagent to explore how auth handles token refresh"
"Use a subagent to verify these changes look correct"

# Define inline
claude --agents '{"reviewer":{"description":"reviews code","prompt":"You are a code reviewer","tools":["Read","Grep"]}}'

# Define as file: .claude/agents/reviewer.md
---
name: reviewer
description: Use for code reviews
model: sonnet
---
You are an expert code reviewer.
```

---

## MCP — Connect External Tools

```bash
claude mcp add github -- npx -y @modelcontextprotocol/server-github
claude mcp add --transport http myserver https://myserver.com/mcp
claude mcp list
claude mcp remove github
claude --mcp-debug          # debug MCP connections
```

---

## Hooks — Automate Actions

```json
// .claude/settings.json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write(*.py)",
      "hooks": [{"type": "command", "command": "black $file"}]
    }]
  }
}
```

**Events:** `PreToolUse` · `PostToolUse` · `PreCompact` · `Notification`

---

## Permissions

```json
// .claude/settings.json
{
  "permissions": {
    "allow": ["Bash(git:*)", "Bash(npm test)", "Read"],
    "deny":  ["Edit(*.env)", "Bash(rm:*)"]
  }
}
```

**Modes:** `plan` (read-only) · `auto-edit` · `auto` · `default` (prompt each time)

---

## CI / Headless Mode

```bash
claude -p "Review for security issues" \
  --output-format json \
  --allowedTools "Read,Grep,Glob" \
  --max-turns 3 \
  > report.json

# Fully automated (trusted env only)
claude -p "Run tests and fix failures" \
  --dangerously-skip-permissions
```

---

## Settings Priority

`Enterprise Managed` → `Local` → `Project` → `User`

```
.claude/settings.json         project (commit to git)
.claude/settings.local.json   personal (gitignore this)
~/.claude/settings.json       global user defaults
```

---

## Git — Commit Config with Team

```bash
git add CLAUDE.md .claude/
git commit -m "Add Claude Code config"
# .claude/settings.local.json → add to .gitignore
```

---

## Quick Reference — Do / Don't

| ✅ Do                           | ❌ Don't                                           |
| ------------------------------ | ------------------------------------------------- |
| Keep CLAUDE.md under 150 lines | Fill it with "write clean code"                   |
| Use `@file` to scope context   | Describe files instead of referencing them        |
| Use `!` for shell commands     | Ask Claude to run simple commands in conversation |
| `/clear` when switching tasks  | Let context drift across unrelated work           |
| Rewind after 2 wrong attempts  | Keep correcting polluted context                  |
| Commit CLAUDE.md + .claude/    | Commit settings.local.json                        |
| Save decisions to workflow.md  | Lose session context to /clear without saving     |
| Name sessions with `/rename`   | Hunt through UUIDs for old sessions               |