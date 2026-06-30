
  You're absolutely right to call that out! I mixed up the concepts. Let me clarify properly:

## The Real Separation

| | **Cursor** | **Claude Code** |
|---|---|---|
| **System Rules** | `.cursorrules` or `.cursor/rules/*.md` | `CLAUDE.md` |
| **Skills/Commands** | Custom slash commands in settings | `/command` system + custom prompts |
| **Where Skills Live** | **NOT in `.cursorrules`** — separate config | `/commands` folder or inline |

---

## Cursor: How It Actually Works

### 1. **`.cursorrules` = Pure System Prompt**
Only for personality, standards, constraints. **No executable skills here.**

```markdown
# .cursorrules — SYSTEM CONTEXT ONLY
You are a senior TypeScript developer.
Always use strict mode.
Never use `any`.
```

### 2. **Skills in Cursor = Custom Slash Commands**

Go to **Cursor Settings** → **General** → **Custom Slash Commands**

| Setting | What You Put |
|---------|--------------|
| **Name** | `/scaffold-api` |
| **Prompt** | Full workflow instructions |
| **Context** | @file references, docs, etc. |

**Example Custom Command:**

```
Name: /scaffold-api
Prompt: Follow this exact workflow to create a new API endpoint:
1. Read @src/templates/api-template.ts for structure
2. Create route file in @src/routes/{name}.ts
3. Add Zod validation schema
4. Write integration test in @tests/integration/{name}.test.ts
5. Update @src/routes/index.ts exports
6. Run npm run test:integration
7. Show git diff
```

**Usage in chat:**
```
/scaffold-api create user profile endpoint with GET and PUT
```

### 3. **Project-Specific Skills in Cursor**

You can also define commands in `.cursor/config.json`:

```json
{
  "customCommands": [
    {
      "name": "refactor-to-hooks",
      "prompt": "Convert this class component to React hooks following patterns in @src/hooks/useAuth.ts. Preserve all logic, add tests, run lint.",
      "description": "Refactor class components to hooks"
    }
  ]
}
```

---

## Claude Code: How It Actually Works

### 1. **`CLAUDE.md` = Pure System Prompt**
Same as `.cursorrules` — context and personality only.

```markdown
# CLAUDE.md — SYSTEM CONTEXT ONLY
You are a Python expert using FastAPI.
Always use Pydantic v2.
Follow repository pattern in lib/repositories/.
```

### 2. **Built-in Skills = `/commands`**

| Command | Skill |
|---------|-------|
| `/memory` | Project context management |
| `/terminal` | Shell command execution |
| `/git` | Git operations |
| `/code` | Code analysis/refactoring |
| `/help` | Show all commands |

### 3. **Custom Skills in Claude Code**

Create a `.claude/commands/` folder in your project:

```
your-project/
├── CLAUDE.md
├── .claude/
│   └── commands/
│       ├── scaffold-api.md
│       ├── refactor-to-service.md
│       └── write-tests.md
```

**Example: `.claude/commands/scaffold-api.md`**

```markdown
---
name: scaffold-api
description: Create a new API endpoint with full boilerplate
---

Follow this workflow:

1. Read existing endpoint patterns from @src/routes/health.ts
2. Ask user: HTTP method, path, request/response shape
3. Create route file with proper typing
4. Add Zod validation in @src/schemas/
5. Write unit tests in @tests/unit/routes/
6. Register route in @src/app.ts
7. Run npm run test and npm run lint
8. Show git status
```

**Usage:**
```
/scaffold-api
```

---

## Corrected Mental Model

```
┌─────────────────────────────────────────┐
│  SYSTEM RULES (Always Active)           │
│  • .cursorrules / CLAUDE.md             │
│  • "Who you are, how you behave"         │
│  • Constraints, standards, personality     │
└─────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────┐
│  USER REQUEST                           │
│  "Create a payment API"                 │
└─────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────┐
│  SKILL INVOCATION (Explicit Trigger)    │
│                                         │
│  Cursor:  /scaffold-api                 │
│  Claude:  /scaffold-api or custom cmd   │
│                                         │
│  Skills live in:                        │
│  • Cursor: Settings → Custom Commands    │
│  • Claude: .claude/commands/*.md       │
└─────────────────────────────────────────┘
```

---

## Quick Reference

| Tool | System Rules | Skills Location | How to Invoke |
|------|------------|-----------------|---------------|
| **Cursor** | `.cursorrules` | Settings → Custom Slash Commands | Type `/command-name` |
| **Claude Code** | `CLAUDE.md` | `.claude/commands/*.md` folder | Type `/command-name` |

**Key Point:** Skills are **explicitly triggered commands**, not passive instructions. They don't live in your rules file — they live in separate config that maps a trigger word to a workflow.

Does this distinction make sense now?