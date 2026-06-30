 
   Here are the **best curated collections** for both system rules and skills:

---

## 🏆 Top Collections for System Rules (`.cursorrules` / `CLAUDE.md`)

### 1. **awesome-cursorrules** ⭐ Most Popular
**GitHub:** `github.com/tugkanboz/awesome-cursorrules` 

- **What's inside:** 50+ `.cursorrules` files for frameworks (React, Python, Node.js, Cypress, Playwright)
- **Special feature:** Shows migration from legacy `.cursorrules` to new **Cursor Rules** (MDC format with metadata)
- **Best for:** Finding ready-to-use rules for specific tech stacks

**Example structure:**
```
frameworks/
├── react-typescript/
├── selenium-python/
├── cypress/
├── playwright/
└── nodejs-api/
```

---

### 2. **matlab/prompts** ⭐ Official & Comprehensive
**GitHub:** `github.com/matlab/prompts` 

- **What's inside:** Curated for MATLAB but includes universal patterns for:
  - Claude Code
  - Cursor
  - GitHub Copilot
  - Windsurf
- **Best for:** Cross-platform prompt engineering principles

---

### 3. **Frontend-King-Mode & Variants**
**GitHub:** `github.com/eltociear/awesome-AI-driven-development` 

- **What's inside:** Specialized "King Mode" prompts:
  - `Frontend-King-Mode.md` — UI/UX perfection
  - `SOLID-Skills.md` — Software design principles
  - `UI-UX-Pro-Max.md` — Design system enforcement
  - `Gemini-King-Mode.md` — Gemini-specific coding discipline

---

## 🛠️ Top Collections for Skills (Claude Code)

### 1. **awesome-claude-skills** ⭐ Official Community Hub
**GitHub:** `github.com/BehiSecc/awesome-claude-skills` 

- **What's inside:** 65+ full-stack development skills covering:
  - React, NestJS, Python
  - DevOps (AWS CDK, Docker)
  - 30+ framework-specific skills
- **Special feature:** Progressive disclosure architecture (skills load efficiently)
- **Best for:** Finding battle-tested skills for common workflows

---

### 2. **travisvn/awesome-claude-skills** ⭐ Curated with Installation Guide
**GitHub:** `github.com/travisvn/awesome-claude-skills` 

- **What's inside:**
  - **Official Anthropic skills:** docx, pdf, pptx, xlsx handling
  - **Development skills:** frontend-design, web-artifacts-builder, mcp-builder
  - **Security skills:** Trail of Bits security audits
  - **Creative skills:** algorithmic-art, canvas-design
- **Best for:** Understanding how skills work + official examples

**Install command:**
```bash
/plugin marketplace add anthropics/skills
```

---

### 3. **mhattingpete/claude-skills-marketplace** ⭐ Full Workflow System
**GitHub:** `github.com/mhattingpete/claude-skills-marketplace` 

- **What's inside:** 4 plugin bundles with 15+ skills:
  - **Engineering Workflow:** feature-planning, git-pushing, test-fixing, review-implementing
  - **Visual Documentation:** architecture-diagram-creator, flowchart-creator, dashboard-creator
  - **Code Operations:** code-execution (97% token savings), code-transfer, code-refactor
  - **Productivity:** code-auditor, codebase-documenter, project-bootstrapper

**Install:**
```bash
/plugin marketplace add mhattingpete/claude-skills-marketplace
```

---

### 4. **obra/superpowers** ⭐ Advanced Workflow Skills
**GitHub:** `github.com/obra/superpowers` 

- **What's inside:** 20+ battle-tested skills with commands:
  - `/brainstorm` — Structured ideation
  - `/write-plan` — Implementation planning
  - `/execute-plan` — Step-by-step execution
  - Skills-search tool
- **Best for:** Complex multi-step workflows

**Install:**
```bash
/plugin marketplace add obra/superpowers-marketplace
```

---

### 5. **alirezarezvani/claude-skills** ⭐ Cross-Platform (53 Skills)
**GitHub:** `github.com/alirezarezvani/claude-skills` 

- **What's inside:** Massive collection across 8 domains:
  - **Engineering:** 18 skills (fullstack, backend, DevOps)
  - **Marketing:** 6 skills (content creator, SEO optimizer)
  - **Product:** 5 skills (roadmap planning, user research)
  - **C-Level:** CTO advisor, tech debt analyzer
  - **Project Management:** 6 skills
  - **Business Growth:** 3 skills
- **Special feature:** Works with **9+ AI agents** (Claude Code, Cursor, Copilot, Codex, etc.)
- **Best for:** Universal skills that work across tools

**Install:**
```bash
# Claude Code
/plugin marketplace add alirezarezvani/claude-skills

# Or specific bundle
/plugin install engineering-skills@claude-code-skills
```

---

### 6. **claude-skills-collection** ⭐ Organized by Category
**GitHub:** `github.com/abubakarsiddik31/claude-skills-collection` 

- **What's inside:** Categorized skills:
  - **Collaboration:** git-pushing, code review, Linear integration
  - **Security:** Trail of Bits security skills, defense-in-depth
  - **Testing:** Playwright automation, systematic debugging
  - **Utilities:** file organizer, invoice parser

---

## 🎯 Quick Reference: Where to Find What

| You Need | Go To |
|----------|-------|
| **Cursor `.cursorrules` templates** | `awesome-cursorrules`  |
| **Universal prompt patterns** | `matlab/prompts`  |
| **"King Mode" style prompts** | `awesome-AI-driven-development`  |
| **Claude Code skills (general)** | `awesome-claude-skills`   |
| **Full engineering workflows** | `claude-skills-marketplace`  |
| **Advanced planning/execution** | `obra/superpowers`  |
| **Cross-platform skills** | `alirezarezvani/claude-skills`  |
| **Security & testing skills** | `claude-skills-collection`  |

---

## 🚀 Pro Tip: Skill Template Structure

From the marketplace repos, here's the standard skill format:

```
my-skill/
├── SKILL.md          # Main instructions with frontmatter
├── reference.md      # Optional deep-dive context
└── scripts/          # Optional Python/JS automation tools
```

**SKILL.md template:**
```markdown
---
name: my-skill-name
description: What it does and when to use it. Be specific about activation triggers.
---

# Skill Title

## When to Use
- User says X
- User mentions Y

## Instructions
Step-by-step workflow...
```

These collections should give you everything you need — from quick copy-paste rules to sophisticated multi-step skills!