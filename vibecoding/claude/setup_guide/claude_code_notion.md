## The Big Picture

Claude Code has three layers working together — **CLAUDE.md** (persistent memory), **Skills** (reusable knowledge packs), and **MCP Servers** (tools that reach the outside world). Get all three right and Claude Code becomes a genuine AI development partner, not just a code autocomplete.

---

## Skills vs GitHub Copilot Skills — Compatibility Answer

The `VoltAgent/awesome-agent-skills` repo is explicitly cross-compatible with Claude Code, GitHub Copilot, Cursor, Gemini CLI, and Windsurf — and includes official skills from companies like Anthropic, Cloudflare, Stripe, and Trail of Bits. So yes, many Copilot-compatible skills transfer. The key is whether the skill is in the standard `SKILL.md` format vs. using tool-specific APIs.

---

## Why Skills Are Clever

Skills use a "progressive disclosure" architecture: metadata loads at ~100 tokens so Claude can see what's available, full instructions load at under 5k tokens only when relevant, and bundled resources load only as needed. This lets multiple skills remain available without bloating the context window.

---

## The MCP Servers I'd Prioritize

From the research, the consensus essentials are:

1. **GitHub MCP** — gives your AI direct access to GitHub's platform so you can manage issues, review pull requests, and analyze code without leaving your conversation.
    
2. **Context7** — instead of relying on training data, it fetches current docs through a documentation-as-context pipeline, so asking about the latest feature of any library gets you accurate, version-specific answers.
    
3. **Playwright MCP** — provides robust cross-browser automation with modern APIs, making it the go-to choice for UI test automation or complex scraping.
    
4. **Filesystem MCP** — gives your AI assistant controlled access to read, create, edit, and organize files on your local machine — fundamental for most workflows.
    

---

## The Single Best Starting Point

The guide artifact above has a **Quick Setup Checklist** at the bottom — follow that top to bottom and you'll have a solid Claude Code setup in under an hour. Start with `awesome-claude-code` on GitHub and `awesomeclaude.ai` as your ongoing discovery resources. Want me to dive deeper into any specific section — like building a custom skill, or setting up MCP for a specific stack (e.g., Next.js + Supabase)?

---
# Claude Code: Complete Practical Guide

> Skills + MCP Servers + Workflows — curated and essential, not exhaustive

---

## Part 1: Understanding the Extension Model

Claude Code has **three layers of extensibility**:

|Layer|What it is|Best for|
|---|---|---|
|**CLAUDE.md**|Persistent memory/rules file in your project|Project context, coding standards, architecture decisions|
|**Skills**|Folders with `SKILL.md` + scripts — loaded on-demand|Repeatable workflows, task-specific knowledge|
|**MCP Servers**|External tools Claude can call (APIs, DBs, browsers)|Real-world actions: GitHub, DBs, browsers, search|

Think of it as: CLAUDE.md = memory, Skills = specialized knowledge packs, MCP = hands that reach the outside world.

---

## Part 2: Claude Skills — What They Are & How to Use Them

### How Skills Work

Skills live in `.claude/skills/` (project-level) or `~/.claude/skills/` (global). Each skill is a folder with a `SKILL.md` file. Claude scans their metadata (~100 tokens), loads full instructions only when relevant (~5k tokens), and runs bundled scripts on demand. This "progressive disclosure" keeps context lean.

```
~/.claude/skills/
├── tdd/
│   ├── SKILL.md          # instructions + frontmatter
│   └── run_tests.sh      # bundled helper
└── pr-review/
    ├── SKILL.md
    └── fetch_diff.py
```

You invoke via `/skill-name` or Claude auto-activates when relevant.

### SKILL.md Structure

```yaml
---
name: my-skill
description: Brief description so Claude knows when to activate this
---
## Instructions
Detailed instructions Claude follows when this skill is invoked.
```

---

## Part 3: Essential Skill Collections (Curated)

### 🏆 Best Starting Points

**[awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)** The meta-resource. Slash-commands, CLAUDE.md templates, hooks, agent orchestrators, plugins. Start here.

**[travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills)** Well-maintained, explains the Skills architecture. Includes official Anthropic skills + community picks.

**[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)** Cross-compatible with Claude Code, GitHub Copilot, Cursor, Gemini CLI. Official skills from Anthropic, Google, Vercel, Stripe, Cloudflare, Trail of Bits. Great for teams using multiple tools.

**[obra/superpowers](https://github.com/obra/superpowers)** 20+ battle-tested skills including TDD, debugging, collaboration patterns. Opinionated and production-ready.

### 🔑 Key Individual Skills to Install

|Skill|What it does|Source|
|---|---|---|
|`test-driven-development`|Forces TDD before any implementation|awesome-claude-skills|
|`systematic-debugging`|Structured debugging before jumping to fixes|BehiSecc/awesome-claude-skills|
|`pr-summary`|Auto-generates PR summaries using `gh` CLI|Official Anthropic docs|
|`using-git-worktrees`|Isolated git worktrees for parallel work|awesome-claude-skills|
|`finishing-a-development-branch`|Guides branch completion workflow|awesome-claude-skills|
|`varlock-claude-skill`|Prevents secrets from appearing in sessions|BehiSecc|
|`webapp-testing`|Playwright-based UI testing|Multiple sources|
|`codebase-visualizer`|Interactive tree view of your repo structure|Official Anthropic docs|
|`mcp-builder`|Guides you to build new MCP servers|ComposioHQ|
|`deep-research`|Multi-step research using external agents|ComposioHQ|

### Can Awesome GitHub Copilot skills work with Claude Code?

**Yes, with caveats.** The `VoltAgent/awesome-agent-skills` repo is explicitly cross-compatible. Skills in standard `SKILL.md` format work across Claude Code, Copilot, Cursor, and Gemini CLI. Skills using VS Code-specific APIs or Copilot-specific syntax won't transfer directly, but the _instructions_ and _scripts_ can usually be adapted by creating a matching `SKILL.md` wrapper.

---

## Part 4: Essential MCP Servers (The Non-Bloated List)

### Tier 1: Install These First (Universal)

**1. GitHub MCP** — `github.com/modelcontextprotocol/servers/github`

```bash
claude mcp add github -s user -- npx -y @modelcontextprotocol/server-github
# Set GITHUB_TOKEN env var
```

Use: Create issues from code, review PRs, search repos, trigger CI — without leaving your terminal. The rewritten Go version supports OAuth (no token needed).

**2. Filesystem MCP** — Official Anthropic

```bash
claude mcp add filesystem -s user -- npx -y @modelcontextprotocol/server-filesystem ~/Projects ~/Documents
```

Use: Read/write files across your project directories. Foundational — most workflows need this.

**3. Context7 MCP** — `upstash/context7`

```bash
claude mcp add context7 -s user -- npx -y @upstash/context7-mcp
```

Use: Fetches **current, version-specific docs** for any library. Eliminates hallucinated APIs. Ask "how do I use X in React 19?" and get accurate, live answers.

**4. Playwright MCP** — Microsoft official

```bash
claude mcp add playwright -s user -- npx -y @playwright/mcp
```

Use: Browser automation, E2E testing, UI debugging, scraping — all through natural language.

### Tier 2: Add Based on Your Stack

**5. Supabase MCP** (if using Supabase) Directly query/manage your Supabase DB, auth, edge functions via Claude.

**6. Brave Search / Fetch MCP**

```bash
claude mcp add fetch -s user -- npx -y @modelcontextprotocol/server-fetch
```

Web search + URL fetching. Grounding Claude in real-time info during coding sessions.

**7. Linear MCP** (if using Linear for project management)

```bash
claude mcp add linear -- npx -y @linear/mcp-server
```

Create/update issues, manage sprints, check project status without context switching.

**8. Figma Dev Mode MCP** (if doing frontend) Exposes live Figma design data — hierarchy, auto-layout, tokens — so Claude generates code against the actual design, not a screenshot guess.

**9. Postgres / SQLite MCP** (if working with databases) Direct DB access for schema exploration, query writing, data inspection.

```bash
claude mcp add postgres -- npx -y @modelcontextprotocol/server-postgres postgresql://localhost/mydb
```

### Tier 3: Situational (Add When You Need Them)

|MCP|Use case|
|---|---|
|**Cloudflare Workers MCP**|Deploy/manage Workers, KV, R2, D1 via Claude|
|**Sentry MCP**|Analyze errors and traces during debugging|
|**Zapier MCP**|Automate multi-app workflows (create ticket → notify Slack → update docs)|
|**Memory Bank MCP**|Persistent cross-session context for large codebases|
|**Docker MCP**|Manage containers and images through Claude|

---

## Part 5: CLAUDE.md — Your Most Important File

This is the file Claude reads at the start of every session. It's your project's "README for Claude."

### Template for a CLAUDE.md

```markdown
# Project: [Name]
[1-2 sentence description of what this is]

## Architecture
- Frontend: Next.js 15 (App Router) + Tailwind
- Backend: FastAPI + PostgreSQL
- Key patterns: Repository pattern, dependency injection

## Coding Conventions
- Always use TypeScript strict mode
- Prefer named exports over default exports
- Tests live alongside source files as *.test.ts

## Before Making Changes
1. Check if a relevant skill exists: /list-skills
2. Run tests first: npm test
3. Never commit secrets or .env files

## Common Commands
- Dev server: npm run dev
- Tests: npm test --watch
- Lint + fix: npm run lint:fix

## Off-limits
- Don't modify anything in /legacy without asking
- Don't change the auth module without review
```

Keep it under 500 lines. Move detailed references to separate files that CLAUDE.md links to.

---

## Part 6: Effective Workflow Patterns

### Pattern 1: TDD Loop

Install the `test-driven-development` skill. Invoke before any feature work:

```
/test-driven-development
> Implement user authentication with JWT
```

Claude will write tests first, then implementation, then verify.

### Pattern 2: PR Review Automation

Using the `pr-summary` skill + GitHub MCP:

```
> Review this PR and check if it matches our coding conventions in CLAUDE.md
```

Claude fetches the diff via GitHub MCP, applies your CLAUDE.md standards, returns structured review.

### Pattern 3: Debug-First Protocol

```
> I have a bug: [describe]. Use the systematic-debugging skill before suggesting fixes.
```

Forces Claude to gather evidence, hypothesize, and verify before patching.

### Pattern 4: Multi-Model Orchestration

Claude Code can use other models as "minions." A popular pattern: use Gemini CLI (free, large context) for broad codebase analysis, Claude Code for precise implementation. The `claude-code-tips` resource by @ykdojo has working scripts for this.

### Pattern 5: Parallel Worktrees

With the `using-git-worktrees` skill, run Claude on multiple branches simultaneously — one fixing a bug, another implementing a feature — without them interfering.

---

## Part 7: Key Resources Directory

|Resource|URL|What's in it|
|---|---|---|
|**awesome-claude-code**|github.com/hesreallyhim/awesome-claude-code|The master list — skills, hooks, commands, agents|
|**awesome-claude-skills (travis)**|github.com/travisvn/awesome-claude-skills|Skills focus, good docs on architecture|
|**awesome-agent-skills (VoltAgent)**|github.com/VoltAgent/awesome-agent-skills|Cross-tool, official vendor skills|
|**awesomeclaude.ai**|awesomeclaude.ai|Aggregated directory of all Claude resources|
|**Claude Code Docs**|code.claude.com/docs|Official docs: skills, hooks, subagents|
|**punkpeye/awesome-mcp-servers**|github.com/punkpeye/awesome-mcp-servers|Curated MCP server list|
|**mcpservers.org**|mcpservers.org|Searchable MCP directory|
|**Claude Code Everything**|github.com/wesammustafa/Claude-Code-Everything-You-Need-to-Know|Setup, prompting, MCP, BMAD method guide|
|**Claude Code Tips**|github.com/ykdojo/claude-code-tips|35+ practical tips with working scripts|

---

## Quick Setup Checklist

```
□ Install Claude Code: npm install -g @anthropic-ai/claude-code
□ Create ~/.claude/CLAUDE.md with your global preferences
□ Create project-level CLAUDE.md in your repo
□ Install Tier 1 MCP servers (GitHub, Filesystem, Context7)
□ Clone awesome-claude-code and pick 3-5 skills to start
□ Add Tier 2 MCPs based on your stack
□ Try the TDD skill on your next feature
□ Check awesomeclaude.ai monthly for new resources
```