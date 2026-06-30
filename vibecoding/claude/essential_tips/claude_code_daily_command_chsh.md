
# Claude Code — Daily Command Cheat Sheet

## Session Control

|Command|What it does|
|---|---|
|`/init`|Scan project, generate starter `CLAUDE.md`|
|`/clear`|Wipe conversation context, fresh start|
|`/compact`|Summarize + compress context (use when session gets long)|
|`/exit`|End session|

## Model & Cost

|Command|What it does|
|---|---|
|`/model`|Switch model (opus / sonnet / haiku)|
|`/cost`|Show token usage + estimated cost for this session|

## Memory & Context

|Command|What it does|
|---|---|
|`/memory`|View and edit Claude's project memory|
|`/add-dir <path>`|Add another directory to Claude's context|

## Modes

|Command|What it does|
|---|---|
|`--print` / `-p`|Non-interactive, pipe output to stdout (great for CI/scripts)|
|`--allowedTools`|Restrict which tools Claude can use in a session|
|`--dangerously-skip-permissions`|Skip confirmation prompts (use in trusted automation only)|

## Useful One-liners (CLI)

```bash
# Ask a quick question without opening interactive session
claude -p "What does the AuthMiddleware class do?" 

# Pipe file content directly
cat lib/auth.dart | claude -p "Review this for security issues"

# Run with only read tools (safe audit mode)
claude --allowedTools "read,grep,glob"

# Feed a task from a file
claude < task.txt
```

## Tool Permissions (in session)

```
# Allow a specific tool mid-session
/allow bash
/allow write

# Check what tools are active
/tools
```

## Keyboard Shortcuts

| Shortcut | Action                       |
| -------- | ---------------------------- |
| `Ctrl+C` | Cancel current generation    |
| `Ctrl+L` | Clear screen (keeps context) |
| Up arrow | Cycle previous prompts       |