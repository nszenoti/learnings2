
# Claude Code – What People Are Actually Doing (Feb 2026)

---

## 🧠 The Mental Model That Changed Everything

The community has converged on one key insight:

> **Claude Code is the executor. Everything else is the planner, reviewer, or parallelizer.**

Your role shifts from "coder" → "orchestrator." You manage outcomes, not keystrokes.

---

## 🏗️ Core Foundation (Non-Negotiable)

### CLAUDE.md — Your #1 Force Multiplier

Every serious user has this. Without it, every session starts cold.

```markdown
# Project Name
## Tech Stack: Next.js 15, Supabase, Stripe, Tailwind v4
## Architecture: /src/app (pages), /src/lib (utils), /src/components
## Rules:
- TypeScript strict mode always
- Server components by default, 'use client' only when needed
- Error handling: Result pattern, not try/catch
- Tests: Vitest, co-located with source
## Commands: pnpm dev | pnpm test | pnpm build
```

Put it in git. Teams at Anthropic keep theirs at ~2,500 tokens and update it after every PR.

### The Memory Hierarchy

|Layer|What it stores|Survives session?|
|---|---|---|
|`CLAUDE.md`|Project rules, stack, patterns|✅ Always|
|`.claude/rules/*.md`|Domain-specific, path-scoped|✅ Always|
|`thoughts/shared/`|Session reasoning, decisions|✅ On disk|
|Session logs|Why changes were made|✅ On disk|
|Conversation context|Active working memory|❌ Compressed away|

---

## ⚡ The Big Patterns Everyone Is Using

### 1. Plan Mode → Auto-Accept (Boris Cherny's own workflow)

From Claude Code's creator himself:

> "I use Plan mode and go back and forth with Claude until I like the plan. Then I switch into auto-accept edits mode and Claude can usually 1-shot it. A good plan is really important!"

This is the single most impactful habit change.

### 2. RPI — Research → Plan → Implement

A structured framework that's become near-universal for complex work:

- **Research** — Claude deeply reads the codebase first (`/init`, explore)
- **Plan** — Produce a detailed, phase-by-phase plan (stored to disk)
- **Implement** — Execute phase by phase, verifying each step

Install in one command:

```bash
curl -fsSL https://raw.githubusercontent.com/acampb/claude-rpi-framework/main/setup-rpi-framework.sh | bash
```

### 3. Git Worktrees — Parallel Claude Sessions

The most talked-about power pattern. Instead of one Claude at a time:

```bash
git worktree add ../project-feature-a -b feature-a
git worktree add ../project-feature-b -b feature-b
# Open each in separate terminal/VS Code window
cd ../project-feature-a && claude "Build the auth module"
cd ../project-feature-b && claude "Build the dashboard"
```

Each session has its own isolated file state. Zero interference. Zero context-switching tax.  
**Tools that wrap this nicely:** `Crystal` (desktop UI), `CCManager`, `agentree`, `ccswarm`

### 4. Sub-Agents / Orchestrator Pattern

Claude spawning specialized Claudes to handle subtasks:

```
You → Orchestrator agent
       ├── Planner agent (architecture)
       ├── Implementer agent (coding)
       ├── Reviewer agent (critique / adversarial QA)
       └── Verifier agent (compile, test, screenshot)
```

Agents live in `.claude/agents/`. Skills inject domain knowledge at spawn time.  
Key insight: **Hooks enforce this loop** — hooks fire even when context is compressed, so rules stay active across long sessions.

### 5. Skills > Slash Commands

The new primitive. Skills = reusable, self-contained workflows.

- Live in `.claude/skills/[name]/SKILL.md`
- Skills from Claude Code copy directly to Antigravity (just rename `.claude/skills/` → `.agent/skills/`)
- Power users build: `/new-feature`, `/review`, `/deploy`, `/diagnose`, `/wrap-up`, `/handoff`

Popular community packs: `awesome-claude-code`, `pro-workflow`, `awesome-ralph`

---

## 🔌 Tool Combos People Actually Use

### Claude Code + Cursor

Many devs use both. Claude Code for heavy agentic/terminal work; Cursor for inline editing speed (Composer model is reportedly 4x faster for autocomplete). Skills are shareable between them via `skillkit`.

### Claude Code + VS Code / Neovim / Emacs

Official VS Code extension is solid. Neovim (`claude-code.nvim`) and Emacs (`claude-code.el`) plugins exist. The `/ide` command connects terminal sessions to your open editor.

### Claude Code + Antigravity (Gemini)

Best for **new projects**:

1. Antigravity → high-level plan, task list, architecture
2. Claude Code → implementation (saves Claude tokens during planning)
3. Antigravity → browser-based testing and visual validation

Not great for: ongoing projects, stability-sensitive work. Most power users stick to Claude Code once a project is live.

### Claude Code + GitHub Actions

Trigger Claude on PR events, issue labels, CI failures. Run automated code review, security scans, test-fix cycles — without a human in the loop.

---

## 🛠️ Essential MCP Servers (The 20% That Does 80% of Work)

> Lesson from the community: "Went overboard with 15 MCP servers. Ended up using only 4 daily."

|MCP Server|What it unlocks|
|---|---|
|**GitHub**|PRs, issues, CI/CD — full dev lifecycle without browser|
|**Playwright**|Browser automation, UI testing, screenshots, form testing|
|**Context7**|Pulls live, version-specific library docs — stops hallucinated APIs|
|**Perplexity / Brave Search**|Web search inside sessions (research + current info)|
|**PostgreSQL / SQLite**|Natural language DB queries|
|**Sequential Thinking**|Structured multi-step reasoning for complex problems|
|**Figma**|Design-to-code with live spec access|
|**Memory MCP**|Knowledge graph persistence across sessions|

**New in 2026:** MCP Tool Search (lazy loading) reduces context usage by up to 95% — you can now add many servers without hitting context limits.

---

## 🔁 The Session Discipline That Separates Power Users

- **Commit often** — small, atomic commits let Claude understand diffs
- `/compact` regularly — manage context window on long sessions
- **Session handoff** — write a `session-handoff.md` before closing so next session picks up context
- **Wrap-up ritual** — `/wrap-up` skill writes what was done, why, and what's next
- **Self-correction** — when you correct Claude, use `/learn-rule` to codify it into `.claude/rules/`

---

## 🌐 The Karpathy Ratio

The benchmark the community now aims for:

> **"80% of my code is written by AI, 20% spent reviewing and correcting it."** — Andrej Karpathy

The best setups are optimized to minimize the correction 20%, not maximize the AI 80%.

---

## TL;DR Decision Tree

```
Starting fresh project?
  → Antigravity (plan) + Claude Code (build)

Ongoing/complex project?
  → Pure Claude Code with strong CLAUDE.md

Multiple features at once?
  → Git worktrees + parallel Claude sessions

Want IDE feel?
  → VS Code extension or Cursor (both backed by Claude Code)

Need live web data / browser testing?
  → Playwright MCP + Perplexity/Brave MCP

Want structure without thinking about it?
  → Install RPI framework, use Plan → Auto-accept workflow
```