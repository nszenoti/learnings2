
     Here's the **complete Claude Code reference** — everything you need in one place:

---

## 📁 File Structure

```
project-root/
├── CLAUDE.md                    # System rules (always active)
├── .claude/
│   └── commands/                # Custom skills
│       ├── create-api.md
│       ├── refactor-module.md
│       └── write-tests.md
└── .claudeignore                # Files to exclude from context
```

---

## 1️⃣ CLAUDE.md (System Rules)

**Location:** Workspace root  
**Purpose:** Global behavior, standards, constraints  
**Auto-applied:** Yes, every prompt

### Template

```markdown
# Role
You are a [senior/architect-level] [language] developer specializing in [domain].

# Tech Stack
- Framework: [React/Next.js/FastAPI/Flutter]
- Language: [TypeScript/Python/Dart/Go]
- Database: [PostgreSQL/MongoDB]
- Key Libraries: [Prisma/Zod/tRPC]

# Code Standards
- Use strict mode / strict types always
- Prefer [pattern] over [anti-pattern]
- Max function length: [X] lines
- Always use [specific convention]

# Architecture Rules
- Follow [MVC/DDD/Clean Architecture]
- Repository pattern for data access
- Service layer for business logic
- Never put business logic in [controllers/components]

# Constraints
- Never use [banned practice]
- Always [required practice]
- Security: [specific rule]
- Performance: [specific rule]

# Workflow
- Explain reasoning before coding
- Create plan first, wait for approval
- Run tests before marking complete
- Use @mentions for file references

# Context
- @src/types/ - type definitions
- @src/lib/ - shared utilities
- @docs/architecture.md - system design
```

### Key Features

| Feature | Syntax | Purpose |
|---------|--------|---------|
| File references | `@src/file.ts` | Give AI context |
| Folder references | `@src/components/` | Include directory |
| Git status | `git status` | Auto-included |
| Shell commands | `!npm test` | Execute & see output |

---

## 2️⃣ .claude/commands/ (Skills)

**Location:** `.claude/commands/*.md`  
**Purpose:** Reusable task workflows  
**Invocation:** `/command-name`

### Skill File Structure

```markdown
---
name: command-name
description: Clear description of what this does and when to use it
---

## Trigger
When user says: ["create api", "scaffold endpoint", "new route"]

## Context (Optional)
Read these first:
- @src/templates/api-template.ts
- @docs/api-conventions.md

## Steps
1. Ask for: HTTP method, route path, request/response shape
2. Create controller file at @src/routes/{name}.ts
3. Add Zod validation schema in @src/schemas/{name}.ts
4. Write integration tests in @tests/integration/{name}.test.ts
5. Register route in @src/app.ts
6. Run `npm run test` and `npm run lint`
7. Show git diff summary

## Validation Checklist
- [ ] All inputs validated
- [ ] Error handling implemented
- [ ] Tests pass
- [ ] Types compile

## Output
Brief confirmation of what was created.
```

### Built-in Commands

| Command | Purpose |
|---------|---------|
| `/memory` | Manage project context & memory |
| `/terminal` | Execute shell commands |
| `/git` | Git operations (commit, diff, branch) |
| `/code` | Code analysis & refactoring |
| `/help` | Show all available commands |
| `/clear` | Clear conversation history |
| `/compact` | Summarize & compact context |

---

## 3️⃣ .claudeignore (Context Control)

**Location:** Workspace root  
**Purpose:** Exclude files from AI context (like `.gitignore`)

### Example

```
# Dependencies
node_modules/
vendor/
.venv/

# Build outputs
dist/
build/
*.min.js

# Secrets
.env
.env.local
*.pem

# Large files
*.mp4
*.zip
datasets/

# IDE
.idea/
.vscode/
*.swp
```

---

## 4️⃣ Essential Usage Patterns

### File References

| Pattern | Example | Result |
|---------|---------|--------|
| Single file | `@src/utils/auth.ts` | Includes file content |
| Directory | `@src/components/` | Includes all files in dir |
| Multiple | `@file1 @file2` | Both included |
| With line | `@src/app.ts:50-60` | Specific lines only |

### Context Management

| Action | Command | When to Use |
|--------|---------|-------------|
| Add to memory | `/memory add [key] [value]` | Save project decisions |
| Recall memory | `/memory recall [key]` | Retrieve saved context |
| Clear context | `/clear` | Start fresh conversation |
| Compact history | `/compact` | Reduce token usage |

### Git Integration

| Task | How |
|------|-----|
| See changes | `git diff` or `/git diff` |
| Stage files | `/git add .` |
| Commit | `/git commit -m "message"` |
| Create branch | `/git checkout -b feature/name` |

---

## 5️⃣ Best Practices

### DOs ✅

| Practice | Why |
|----------|-----|
| Start with plan | "Come up with a plan first, don't code yet" |
| Use @mentions | `@src/file.ts` gives precise context |
| Be specific | "Refactor UserService" not "fix this" |
| Ask for diff | "Show me the git diff before finishing" |
| Iterate small | One feature per conversation |
| Use skills | `/command` for repeatable workflows |

### DON'Ts ❌

| Anti-pattern | Fix |
|--------------|-----|
| Vague requests | Add context: stack, constraints, examples |
| Long conversations | Start new session for new tasks |
| No file references | Use `@` to point to relevant code |
| Accept without review | Always review generated code |
| Ignore errors | Ask AI to fix failing tests/lint |

---

## 6️⃣ Quick Reference Card

```
┌─────────────────────────────────────────┐
│  CLAUDE CODE ESSENTIALS                 │
├─────────────────────────────────────────┤
│  RULES (Always On)                      │
│  └── CLAUDE.md @ project root           │
│      └── Role, Stack, Standards         │
│                                         │
│  SKILLS (On Demand)                     │
│  └── .claude/commands/*.md              │
│      └── /command-name to invoke        │
│                                         │
│  IGNORE (Context Filter)                │
│  └── .claudeignore @ project root       │
│      └── Exclude files from context     │
│                                         │
│  KEY COMMANDS                           │
│  ├── @file.ts → Reference file          │
│  ├── /memory → Context management       │
│  ├── /terminal → Shell access           │
│  ├── /git → Git operations              │
│  └── /help → Show all commands          │
│                                         │
│  WORKFLOW                               │
│  1. CLAUDE.md sets the rules            │
│  2. User asks with @context             │
│  3. AI follows rules + context          │
│  4. /skill for complex workflows        │
│  5. Review diff, iterate                │
└─────────────────────────────────────────┘
```

---

## 7️⃣ Example Complete Setup

### CLAUDE.md
```markdown
# Role
Senior TypeScript backend engineer (Node.js/FastAPI).

# Stack
- Runtime: Node.js 20
- Framework: Express + tRPC
- ORM: Prisma
- DB: PostgreSQL
- Tests: Vitest + Supertest

# Rules
- Strict TypeScript, no `any`
- Repository pattern mandatory
- Zod for all external inputs
- tRPC routers in @src/routers/
- Services in @src/services/

# Constraints
- Never expose DB models directly
- Always handle async errors
- Log with structured logger (pino)
- Run `npm run test:unit` before done
```

### .claude/commands/create-endpoint.md
```markdown
---
name: create-endpoint
description: Scaffold tRPC router with service and tests
---

## Trigger
["create endpoint", "add route", "new tRPC"]

## Steps
1. Ask: procedure type (query/mutation), input schema, output
2. Create router: @src/routers/{name}.ts
3. Create service: @src/services/{name}Service.ts
4. Add tests: @tests/unit/services/{name}Service.test.ts
5. Register in @src/routers/_app.ts
6. Run `npm run test:unit` + `npm run lint`
7. Show git diff
```

### Usage
```
User: create endpoint for user password reset
AI: [executes skill steps, asks for schema details, generates code, runs tests]
```

---

This covers **everything essential** for Claude Code mastery. Save this as your quick reference!