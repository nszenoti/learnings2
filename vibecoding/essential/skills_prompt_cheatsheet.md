
    Here's your **high-level cheatsheet** — copy-paste ready:

---

## 📋 System Rules Cheatsheet

| Tool | File Name | Location | Auto-Applied? |
|------|-----------|----------|---------------|
| **Cursor** | `.cursorrules` | Workspace root | ✅ Yes |
| **Cursor (new)** | `.cursor/rules/*.md` | `.cursor/rules/` folder | ✅ Yes (multiple files) |
| **Claude Code** | `CLAUDE.md` | Workspace root | ✅ Yes |
| **GitHub Copilot** | `copilot-instructions.md` | `.github/` folder | ✅ Yes |
| **Windsurf** | `.windsurfrules` | Workspace root | ✅ Yes |
| **Aider** | `CONVENTIONS.md` | Workspace root | ✅ Yes |

### Rules Content Template
```markdown
# Role
[Who AI is: senior X developer]

# Stack
- Framework: [React/Flutter/FastAPI]
- Language: [TypeScript/Python/Dart]
- Key libs: [specific versions]

# Standards
- [Always do X]
- [Never do Y]
- [Use pattern Z]

# Constraints
- [Security rule]
- [Performance rule]

# References
- @file or @folder for context
```

---

## 🛠️ Skills Cheatsheet

| Tool | Location | File Format | How to Invoke |
|------|----------|-------------|---------------|
| **Claude Code** | `.claude/commands/*.md` | Markdown + frontmatter | `/command-name` |
| **Cursor** | Settings → Custom Slash Commands | UI only (no files) | `/command-name` |
| **GitHub Copilot** | `.github/prompts/*.md` | Markdown | `@github/command` |

### Claude Code Skills Structure
```
project/
├── CLAUDE.md              # System rules (always on)
├── .claude/
│   └── commands/
│       ├── create-api.md      # /create-api
│       ├── refactor-bloc.md   # /refactor-bloc
│       └── write-tests.md     # /write-tests
```

### Skill File Template
```markdown
---
name: command-name
description: What this does and when to use it
---

## Trigger
When user says: ["keyword1", "keyword2"]

## Steps
1. [Action with @file references]
2. [Action]
3. [Validation command]
4. [Confirm completion]

## Output
[Expected result]
```

---

## 🎯 Quick Decision Matrix

| You Want | Use |
|----------|-----|
| Global standards always applied | **System Rules** (root file) |
| Reusable task workflow | **Skills** (commands folder) |
| Project-specific behavior | Rules in repo, skills in repo |
| Personal shortcuts only | Cursor settings (not shareable) |
| Team-shared workflows | Claude Code `.claude/commands/` |

---

## 🔥 One-Liner Summary

> **Rules = "Who you are"** (constant)  
> **Skills = "What you do"** (on demand)

| | Rules | Skills |
|---|---|---|
| **When** | Always | Triggered |
| **Where** | Root file | `commands/` folder |
| **What** | Constraints & standards | Step-by-step workflows |
| **Shareable** | ✅ Git commit | ✅ Git commit (Claude) / ❌ No (Cursor) |

---

## 📁 Recommended Project Structure

```
my-project/
├── .cursorrules (or CLAUDE.md)     # Pick ONE based on your IDE
├── .cursor/rules/                   # If using Cursor multiple rules
│   ├── backend.md
│   └── frontend.md
├── .claude/commands/                # If using Claude Code
│   ├── scaffold-feature.md
│   ├── refactor-service.md
│   └── add-migration.md
├── .github/copilot-instructions.md  # If using Copilot
└── src/...
```

**Pick your primary AI tool** and use its format — don't maintain all simultaneously unless necessary.