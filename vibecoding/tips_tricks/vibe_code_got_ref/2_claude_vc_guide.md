
# ⚡ Vibe Coding — The Complete Master Reference

> **Your single go-to notebook for effectively leveraging AI coding agents**  
> Updated: Feb 2026 · Covers: Claude Code · Cursor · Windsurf · Copilot · MCP · Multi-Agent Systems

---

## 📑 Table of Contents

1. [The Mindset Shift](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#1-the-mindset-shift)
2. [Tool Ecosystem](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#2-tool-ecosystem-2025-26)
3. [Core Workflow — Explore → Plan → Build → Ship](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#3-core-workflow)
4. [Plan Mode — Gate Before You Build](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#4-plan-mode)
5. [Prompting Strategy & Mastery](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#5-prompting-strategy--mastery)
6. [Context Engineering](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#6-context-engineering)
7. [CLAUDE.md / Rules Files — Your Agent's Constitution](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#7-claudemd--rules-files)
8. [agents.md — Multi-Agent Orchestration](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#8-agentsmd--multi-agent-orchestration)
9. [Skills — Modular Domain Knowledge](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#9-skills--modular-domain-knowledge)
10. [Hooks — Deterministic Automation](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#10-hooks--deterministic-automation)
11. [Slash Commands — Repeatable Workflows](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#11-slash-commands--repeatable-workflows)
12. [MCP — Model Context Protocol](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#12-mcp--model-context-protocol)
13. [Persistent Notes & Memory Management](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#13-persistent-notes--memory-management)
14. [Context Rot — Detection & Fixes](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#14-context-rot--detection--fixes)
15. [Security, Quality & Production Readiness](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#15-security-quality--production-readiness)
16. [Git Hygiene for Vibe Coders](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#16-git-hygiene-for-vibe-coders)
17. [Anti-Patterns & Failure Modes](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#17-anti-patterns--failure-modes)
18. [Advanced Patterns & Power Tips](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#18-advanced-patterns--power-tips)
19. [Session Checklists](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#19-session-checklists)
20. [Quick Reference Cheat Sheet](https://claude.ai/chat/22d2f9a4-944d-4f7c-9bde-4b63f16a5a21#20-quick-reference-cheat-sheet)

---

## 1. The Mindset Shift

> _"The developer's role shifts from code writer to solution architect, AI orchestrator, and quality validator."_

### Old vs. New Mental Model

|Old Role|New Role|
|---|---|
|Line-by-line code writer|Intent communicator + outcome definer|
|Syntax expert|Architecture thinker|
|Solo implementer|AI orchestrator & director|
|Bug fixer|Reviewer, validator, course-corrector|
|Domain knowledge holder|Context supplier to the agent|

### The Core Truth

- Your **10% judgment** is now worth **1000x** — Kent Beck, after 52 years of coding
- You are the **security layer**, the **architectural guardian**, and the **QA gate**
- AI is like a **very fast junior dev** with perfect skills but complete amnesia every session
- The agent optimizes for **syntactically correct code**, not necessarily **secure or maintainable** code
- You are not "vibing" — you are doing **rigorous software engineering with a powerful assistant**

### What Vibe Coding Is Good For

- Rapid prototyping and proof-of-concepts
- Boilerplate and scaffolding generation
- Exploring unfamiliar tech stacks quickly
- Translating business logic into working code
- Refactoring and modernizing legacy systems
- Internal tools, automation scripts, weekend projects
- Full-stack apps with clearly defined requirements

### Honest Limitations

- 45% of AI-generated code contains security flaws (Veracode, 2025)
- Technical debt compounds fast without active review
- Black-box code you don't understand = real operational risk
- Subtle bugs only surface under production load
- Context amnesia: agent forgets everything between sessions unless you manage it

---

## 2. Tool Ecosystem 2025–26

### Primary AI Coding Environments

|Tool|Best For|Key Strength|
|---|---|---|
|**Claude Code**|Complex codebases, agentic workflows|Full codebase awareness, CLAUDE.md, sub-agents, hooks, 30+ hr autonomous runs|
|**Cursor**|Daily dev workflow|Agent Mode, Plan Mode, .cursorrules, deep multi-file editing|
|**Windsurf**|Enterprise / high-stakes engineering|Cascade multi-step agentic tasks, Instant Apply for 50-file refactors|
|**GitHub Copilot Workspace**|GitHub-native teams|42% market share, reads issues → writes code → opens PRs autonomously|
|**Replit Agent**|Non-devs, full-stack prototypes|Browser IDE + deploy in one place, 200-min Max Autonomy Mode|
|**Bolt.new**|Weekend hackathons|No setup, instant deploy, browser-based|
|**Lovable / v0**|UI/UX prototypes|Non-technical teams, React component generation|
|**Aider**|OSS / CLI-first developers|Open-source, multi-file edits, smart git commits|

### Orchestration & Infrastructure

|Tool|Purpose|
|---|---|
|**CrewAI / AutoGen**|Multi-agent frameworks — parallel specialized agent roles|
|**MCP Servers**|Connect agents to external tools (DBs, APIs, GitHub, Jira, Slack)|
|**Claude Code SDK**|Build custom agentic tools, internal automation, batch processing|
|**viwo-cli**|Run Claude Code in Docker + git worktrees for safe autonomous mode|
|**Git Worktrees**|Parallel agent sessions on the same repo|

### Model Selection by Task

|Task|Best Model|
|---|---|
|Architecture design, reasoning|Claude Opus (complex reasoning)|
|Daily implementation|Claude Sonnet / GPT-4o|
|Inline completions|Local models (Codestral, Qwen2.5 Coder)|
|Multimodal (wireframes → code)|Gemini (1M+ context, visual inputs)|
|Verifiable correctness tasks|o1/o3 reasoning models|

---

## 3. Core Workflow

> **The golden sequence: Explore → Plan → Implement → Review → Iterate → Ship**

### Step 1 — EXPLORE: Define the "What" Before the "How"

- Create wireframes in **Excalidraw** or hand-drawn sketches
- Write a **README** or brief spec describing requirements in plain language
- Commit UI mockups/screenshots to `/mocks` and reference them in prompts
- Use voice input (SuperWhisper) to describe your idea naturally
- Map the goal into smaller sub-tasks before opening the agent

> **DO NOT skip this step.** Agents that jump straight to code make architectural decisions for you — often wrong ones.

### Step 2 — PLAN: Force Architecture First

- Explicitly say: **"Do NOT write any code yet — give me a plan first"**
- Use **Plan Mode** (see Section 4) to force structured planning
- Ask for a `plan.md` file you can review, edit, and track as a checklist
- Review the data model, architecture choices, and implementation approach
- Challenge assumptions before approving

### Step 3 — IMPLEMENT: Small, Reviewable Slices

- Break features into **sub-tasks** — implement one slice at a time
- Never prompt for the entire app at once
- After each working chunk, **stop and review** before proceeding
- Use `plan.md` as working memory — check off tasks as you go
- Reference existing patterns: _"Follow the style in @src/api/users.ts"_

### Step 4 — REVIEW: You Are the QA Layer

- **Read the generated code** — you own it, whether you wrote it or not
- Run tests before moving to the next feature
- Check for hardcoded secrets, missing error handling, auth gaps
- Ask the agent to **self-review** for issues before you review
- Use browser devtools (inspector, console, network) to validate UI behavior

### Step 5 — ITERATE: Close Feedback Loops Fast

- Paste **full error messages + stack traces**, not summaries
- State what you expected vs. what happened
- Time-box sessions to 2–3 hours to maintain quality
- If stuck in a loop: `/clear` context and start fresh with the specific problem

### Step 6 — SHIP: Deploy Early, Refine Often

- The best sessions end with **something running**
- For prototypes: ship fast, iterate based on real feedback
- For production: enforce a disciplined review gate before merge
- Document what the AI built so future you can extend and debug it

---

## 4. Plan Mode

> _"The most skipped step — and the most important one."_

### What Plan Mode Does

Plan Mode puts the agent into **architect mode** — it can observe, analyze, and plan but **cannot modify any files**. This forces structured thinking before any code is written.

### How to Activate

- **Claude Code**: Press `Shift+Tab` twice to enter Plan Mode
- **Cursor**: Use Ask Mode (vs. Agent Mode) for planning without file changes
- **Any tool**: Prompt-force it: _"Analyze this codebase and create a plan. Do NOT write or edit any files."_

### What to Expect from Plan Mode

- Consistently formatted, reasonable-verbosity responses
- Clear architectural breakdown before implementation
- A checklist of tasks you can track and approve step by step
- Identification of risks, edge cases, and dependencies upfront

### Plan Mode Prompts

```
"Before we begin, analyze the existing codebase and create a plan.md.
Include: architecture decisions, files to create/modify, data model changes,
edge cases to handle, and risks. Do NOT write any implementation code yet."

"First, review @CLAUDE.md and @plan.md. List which rules apply to this task,
then show me your implementation plan. Wait for my approval before coding."

"What are the 3 main approaches we could take here? List tradeoffs for each.
I'll choose one before you proceed."
```

### The Plan File Pattern

Ask the agent to write a `plan.md` at the start of every complex task:

```markdown
# Feature: User Authentication

## Approach
JWT tokens in httpOnly cookies, Supabase for user storage

## Files to Create
- src/api/auth/login.ts
- src/api/auth/logout.ts
- src/middleware/requireAuth.ts

## Files to Modify
- src/app/layout.tsx (add auth provider)
- .env.example (add new vars)

## Implementation Order
- [ ] 1. Create auth middleware
- [ ] 2. Implement login endpoint
- [ ] 3. Implement logout + token refresh
- [ ] 4. Add route protection
- [ ] 5. Write tests

## Risks
- Session management edge cases
- Token refresh race conditions
```

---

## 5. Prompting Strategy & Mastery

> _"In vibe coding, your prompt is your source code. Garbage in, garbage out."_

### The Prompt Power Formula

Every strong prompt contains these layers:

```
[CONTEXT]    — Stack, frameworks, existing patterns to follow
[CONSTRAINT] — What NOT to do, which files to leave alone
[GOAL]       — The specific outcome you want
[FORMAT]     — Structure, response shape, file names
[BOUNDARY]   — Scope limit — don't expand beyond this
[GATE]       — "Plan first, wait for approval before coding"
[EDGE CASES] — Explicit scenarios to handle
```

### Weak vs. Strong Prompt Examples

**❌ Weak:**

```
build me a login system
```

**✅ Strong:**

```
We're using Next.js 14, TypeScript 5, PostgreSQL with Prisma ORM, and Supabase Auth.

Implement email + password login. Requirements:
- JWT stored in httpOnly cookies (not localStorage)
- Rate limiting: 5 failed attempts per IP per 15 min
- Password reset flow via Resend email API
- Input validation with Zod on both client and server
- Follow the patterns already used in @src/api/users.ts

Do NOT: add new npm packages, modify the DB schema, touch the frontend layout.

Create plan.md first. Wait for my approval before writing any implementation code.
```

---

**❌ Weak error report:**

```
it doesn't work
```

**✅ Strong error report:**

```
Getting this 500 error when submitting the login form:

Error: Invalid `prisma.user.findUnique()` invocation
Unknown field `emailAddress` for select statement

Relevant file: @src/api/auth/login.ts

Expected: successful DB lookup by email
Actual: Prisma throws on unknown field

The user table has a column called `email`, not `emailAddress`.
Fix only the field name — don't change anything else.
```

### High-Value Prompt Patterns (Save These)

|Pattern|Prompt|
|---|---|
|**Gate planning**|"Create a plan. Do NOT write code until I approve."|
|**Rules enforcement**|"Review @CLAUDE.md first. List which rules apply, then implement."|
|**Self-review**|"Before returning, review your output for security issues and list any concerns."|
|**Scope control**|"Only modify the files listed. Do not touch anything else."|
|**Tradeoff analysis**|"What are 3 approaches here? List pros/cons. I'll choose."|
|**TDD**|"Write failing tests first. Then implement until tests pass."|
|**Hypothesis mode**|"Don't make any changes. List 3 hypotheses for what's causing this bug."|
|**Assumption audit**|"Before you start coding, list all assumptions you're making."|
|**Walkthrough request**|"After building this component, walk me through what it does so I can maintain it."|
|**Negative constraints**|"Build this dashboard. Do NOT use any external charting libraries."|
|**Model switch signal**|If repeating: `/clear` and start fresh with: "Forget prior context. Here's the specific problem:"|

### Prompting Strategy by Task Type

|Task Type|Strategy|
|---|---|
|New feature (< 3 files)|Single detailed prompt with constraints|
|New feature (multi-file)|Plan first → approve → implement slice by slice|
|Bug fix|Paste full error + context + "fix only this, nothing else"|
|Refactor|"Analyze first. Preserve behavior. List what will change."|
|Architecture decision|"Give me 3 approaches + tradeoffs. No code yet."|
|Security review|"Audit this code as an adversarial security reviewer."|
|Unknown codebase|"Explore the codebase and explain the architecture before we begin."|
|Complex automation|Multi-agent with specialized roles (see Section 8)|

---

## 6. Context Engineering

> _"The biggest skill gap between average and expert vibe coders is context management."_

### Give the Agent a Map of Your Codebase

Generate a project tree (exclude noise):

```bash
tree -I "node_modules|*.log|.git|dist|build" -L 6 > project-tree.txt
```

Reference it in every first prompt of a session:

```
Here's our project structure: @project-tree.txt
We're working on the authentication module today.
```

### The Three Levels of Context

|Level|What to Include|When|
|---|---|---|
|**Session Context**|Current task, relevant files, recent decisions|Every session start|
|**Project Context**|Tech stack, architecture, conventions, constraints|In CLAUDE.md|
|**Domain Context**|Business rules, data model, integration quirks|In /docs files, skill files|

### Context Layering by Task Complexity

- **Simple task**: Minimal context — just the relevant file + goal
- **Medium feature**: Stack info + existing patterns to follow + constraints
- **Complex system**: Full architecture overview + plan.md + all relevant file references

### Context Priming at Session Start

Always start a new session with:

```
Project: [name]
Stack: [technologies]
We're working on: [specific task]
Relevant files: @[file1] @[file2]
Constraints: [key rules]
First, review @CLAUDE.md. Then [task].
```

### Multi-Modal Context

- Commit wireframes/screenshots to `/mocks` — agents can read images
- Paste API documentation, schema definitions, or OpenAPI specs directly
- Reference URLs to documentation you want the agent to follow
- Use MCP servers to give agents live access to your actual data sources
- Voice-describe complex UX flows using voice-to-text tools

---

## 7. CLAUDE.md / Rules Files

> _"This file is your agent's constitution — its primary source of truth for how your repo works."_

### What Rules Files Do

|File|Tool|Scope|
|---|---|---|
|`CLAUDE.md`|Claude Code|Project memory — auto-loaded every session|
|`.cursorrules`|Cursor|Project-level AI behavior guidelines|
|`.windsurfrules`|Windsurf|Same concept, Windsurf-specific|
|`~/.claude/CLAUDE.md`|Claude Code|Global user preferences across all projects|

### CLAUDE.md Structure — What to Include

```markdown
# Project: [Name]

## Tech Stack
- Backend: Python 3.11, FastAPI 0.104
- Frontend: Next.js 14, React 19, TypeScript 5.3
- Database: PostgreSQL 15, Prisma ORM
- Auth: Supabase JWT
- Styling: Tailwind CSS only (no inline styles)

## Architecture
- API routes: /src/api — one file per resource
- State: Zustand only — no Redux, no Context for global state
- Components: /src/components — functional only, no class components
- Tests: /src/tests — Jest + React Testing Library

## Code Standards
- Strict TypeScript — no `any` types
- Functions max 40 lines — split if longer
- All new endpoints require input validation (Zod)
- Error handling: never expose stack traces to client

## Conventions
- File naming: kebab-case for files, PascalCase for components
- Import order: stdlib → external → internal → relative
- Commit messages: conventional commits format

## CRITICAL — YOU MUST
- Always review existing patterns in /src before implementing
- NO new npm packages without asking me first
- NEVER modify database schema directly — ask first
- NEVER hardcode secrets — use environment variables
- Add new env vars to .env.example with descriptions

## Workflow
- Create plan.md before any task touching > 2 files
- Write tests before or alongside implementation
- Commit after each working feature slice

## Common Commands
- Run tests: `npm run test`
- Build: `npm run build`
- DB migrations: `npx prisma migrate dev`
- Lint: `npm run lint`
```

### Rules File Best Practices

- **Start small**: 200–300 lines, not 1000+. Grow it over time.
- **Declarative bullets**: AI reads bullets better than paragraphs
- **Strong emphasis markers**: Use `YOU MUST`, `CRITICAL:`, `NEVER`, `IMPORTANT:`
- **Treat as a living document**: Update it every time you catch a repeated mistake
- **Canary instructions**: Add a test line like _"If you read this file, say 'CLAUDE.md loaded' at the start"_
- **Session activation**: Start prompts with `"First, review @CLAUDE.md, then..."` to ensure it's read
- **Force self-check**: _"List which rules apply to this task, then implement"_

### File Hierarchy (Claude Code)

```
~/.claude/CLAUDE.md          ← Global user preferences
/project/CLAUDE.md           ← Project rules (most important)
/project/src/CLAUDE.md       ← Folder-specific rules
/project/.claude/
  settings.json              ← Hooks, permissions, env vars
  settings.local.json        ← Personal overrides (gitignored)
  commands/                  ← Slash commands (team-shared)
  commands/personal/         ← Personal slash commands (gitignored)
  agents/                    ← Custom agent definitions
  skills/                    ← Skill folders (auto-discovered)
  rules/                     ← Modular rule files (auto-loaded)
```

### .claude/rules/ — Modular Rules

Break large CLAUDE.md into modular rule files for clarity:

```
.claude/rules/
  code-style.md
  security.md
  testing-standards.md
  api-conventions.md
  orchestrator-protocol.md   ← Auto-loaded on plan approval
```

---

## 8. agents.md — Multi-Agent Orchestration

> _"For complex, multi-layered systems, a single AI isn't enough."_

### What agents.md Does

`agents.md` (or custom agent definition files in `.claude/agents/`) defines **specialized sub-agents** with specific roles, permissions, and instructions. The orchestrating agent delegates to them.

### Autonomy Escalation Model

|Level|Pattern|Use For|
|---|---|---|
|**L1 — Single Prompt**|One message → one result|Simple, bounded tasks|
|**L2 — Conversation**|3–8 message back-and-forth|Medium features|
|**L3 — Agentic Session**|Multi-file autonomous work|Full features with supervision|
|**L4 — Multi-Agent**|Parallel specialized agents|Complex systems, enterprise|

### Common Agent Role Patterns

```markdown
# .claude/agents/code-reviewer.md

## Role: Security & Quality Reviewer
You are a senior security engineer. When invoked, review the code diff for:
- SQL injection and input validation gaps
- Exposed secrets or API keys
- Missing authentication checks
- Error handling that leaks internals
- Race conditions and concurrency issues

Return a structured report: [CRITICAL] [WARNING] [INFO] issues.
Do not rewrite code — only report findings.
```

```markdown
# .claude/agents/architect.md

## Role: System Architect
You are a senior architect. When invoked for planning:
- Analyze the request against the existing architecture
- Identify all systems and files that will be affected
- Propose the minimal viable implementation approach
- Flag technical debt risks
- Output a structured plan.md

Do NOT write implementation code. Planning only.
```

### Multi-Agent Patterns

**The Reflection Loop:**

```
Agent writes code → Agent self-reviews → Agent revises → Human reviews
Force with: "Before returning, self-review your output and fix any issues you find."
```

**The Orchestrator Pattern:**

```
Orchestrator reads ticket/task
→ Delegates to Architect Agent (planning)
→ Delegates to Implementation Agent (coding)
→ Delegates to Security Agent (review)
→ Delegates to Test Agent (testing)
→ Reports back to human for final approval
```

**The Parallel Pattern:**

```
Run multiple agents simultaneously using git worktrees:
- Agent A: implement feature on branch feature/A
- Agent B: write tests for same feature on branch feature/A-tests
- Merge when both done
```

**The Issue → PR Pipeline:**

```
Agent reads GitHub issue
→ Explores codebase for relevant context
→ Plans implementation
→ Writes code + tests
→ Runs tests (hook verifies passing)
→ Opens PR with description
→ Human reviews and merges
```

### Cost Management for Multi-Agent

- Run **expensive agents** (Opus) sequentially on complex reasoning
- Run **cheap agents** (Sonnet) in parallel for reviews and routine tasks
- Use sub-agents for isolated work to keep main context clean
- Set **max tool-use turns** to prevent runaway agents

---

## 9. Skills — Modular Domain Knowledge

> _"Skills are the agent's auto-loaded specialist brain for specific domains."_

### What Skills Are

Skills are **folders** in `.claude/skills/[name]/` containing a `SKILL.md` file plus optional supporting scripts and resources. Unlike slash commands (manually invoked), **skills activate automatically** when the agent determines the task matches the skill's description.

### SKILL.md Structure

```markdown
---
name: react-patterns
description: Expert React guidance for hooks, state management, and component patterns.
  Use when working with React components, hooks, context, or performance optimization.
allowed-tools: Read, Grep, Glob, Write, Edit
---

# React Development Expert

## When This Skill Applies
Tasks involving React components, custom hooks, state management, or component architecture.

## Core Guidelines
- Prefer functional components with hooks — no class components
- Extract reusable logic into custom hooks in /src/hooks
- useState for local state, Zustand for shared state (no Context for global)
- Memoize expensive calculations with useMemo/useCallback
- Follow AAA pattern for tests: Arrange, Act, Assert

## Patterns in This Codebase
- See @src/components/Button.tsx for button patterns
- See @src/hooks/useAuth.ts for auth hook pattern
- See @src/stores/userStore.ts for Zustand store pattern

## Anti-patterns to Avoid
- No prop drilling more than 2 levels — use store
- No useEffect for data fetching — use React Query
- No inline event handlers on large lists — extract handlers
```

### Skill Discovery Rules

- The `description` field is **critical** — the agent uses it to decide when to activate the skill
- Include **concrete use cases**, **file types**, and **technical terms** the user would naturally mention
- Stack multiple skills — Claude coordinates their use automatically
- Skills auto-discover from `.claude/skills/` — no manual registration needed

### Useful Skill Types to Create

|Skill|When It Activates|
|---|---|
|`testing-patterns`|When writing tests, mocks, TDD|
|`api-design`|When creating new endpoints|
|`security-review`|When implementing auth, input handling|
|`database-patterns`|When writing queries, migrations|
|`error-handling`|When adding try/catch, error boundaries|
|`accessibility`|When building UI components|
|`performance`|When optimizing, lazy loading|
|`documentation`|When writing docstrings, READMEs|

### Skills vs. Slash Commands vs. CLAUDE.md

|Feature|CLAUDE.md|Slash Command|Skill|
|---|---|---|---|
|**Activation**|Always loaded|Manual `/command`|Auto by relevance|
|**Scope**|Project-wide rules|Explicit workflow trigger|Domain-specific task|
|**Best for**|Static conventions|Repeatable multi-step workflows|Specialized domain knowledge|
|**Format**|Markdown prose/bullets|Step-by-step instructions|Structured expertise + examples|

---

## 10. Hooks — Deterministic Automation

> _"Hooks are the 'must-do' rules that complement the 'should-do' suggestions in CLAUDE.md."_

### What Hooks Do

Hooks fire **shell commands or agent checks** at specific lifecycle events in Claude Code. They provide **deterministic control** — ensuring certain things always happen regardless of what the LLM decides.

### Hook Event Types

|Event|When It Fires|
|---|---|
|`PreToolUse`|Before any tool (Bash, Edit, Write, etc.) executes|
|`PostToolUse`|After a tool executes|
|`Notification`|When agent sends a notification|
|`Stop`|Before the agent marks a task as complete|
|`UserPromptSubmit`|When user submits a prompt|

### Hook Types

|Type|Behavior|Use When|
|---|---|---|
|`command`|Runs a shell command|Simple deterministic checks|
|`prompt`|Single LLM call to evaluate|Judgment-based decisions|
|`agent`|Spawns a full sub-agent with tool access|Complex verification against codebase state|

### Practical Hook Examples

**Block commits until tests pass (Block-at-Submit):**

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "test -f /tmp/agent-pre-commit-pass || (npm run test && touch /tmp/agent-pre-commit-pass)",
        "block_on_error": true
      }]
    }]
  }
}
```

**Inject today's date at session start:**

```json
{
  "hooks": {
    "UserPromptSubmit": [{
      "hooks": [{
        "type": "command",
        "command": "python3 scripts/get-dates.py"
      }]
    }]
  }
}
```

**Verify tests pass before Stop (Agent Hook):**

```json
{
  "hooks": {
    "Stop": [{
      "hooks": [{
        "type": "agent",
        "prompt": "Verify that all unit tests pass. Run the test suite and check results.",
        "timeout": 120
      }]
    }]
  }
}
```

**Non-blocking hint if agent does something suboptimal:**

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write",
      "hooks": [{
        "type": "command",
        "command": "echo 'Reminder: Did you add this file to the test suite?'",
        "block_on_error": false
      }]
    }]
  }
}
```

### Hook Best Practices

- Use **Block-at-Submit** (at commit time), NOT Block-at-Write — blocking mid-plan confuses the agent
- **Hint Hooks**: non-blocking feedback for suboptimal behavior
- Keep hooks **fast** — slow hooks break the development flow
- Hooks with `type: agent` have up to 50 tool-use turns and 60s default timeout
- Run `/hooks` command in Claude Code for an interactive hook configuration UI
- Configure hooks in `.claude/settings.json` — personal overrides in `.claude/settings.local.json` (gitignored)

---

## 11. Slash Commands — Repeatable Workflows

> _"Transform Claude Code from a chatbot into a deterministic workflow engine."_

### What Slash Commands Are

Markdown files in `.claude/commands/[name].md` that you invoke with `/command-name`. They define **explicit, repeatable multi-step workflows** you want to trigger on demand — not auto-activated like Skills.

### Creating a Slash Command

```markdown
<!-- .claude/commands/new-feature.md -->
# New Feature Workflow

1. Review @CLAUDE.md for project conventions
2. Read the feature spec from the message argument: $ARGUMENTS
3. Explore the relevant existing code (use Glob/Grep, don't assume)
4. Create feature-plan.md with:
   - Approach and architecture decisions
   - List of files to create/modify
   - Data model changes (if any)
   - Test plan
5. Wait for user approval before writing ANY implementation code
6. After approval, implement slice by slice, committing after each working piece
7. Run tests after implementation
8. Update CLAUDE.md if new patterns were established
```

```markdown
<!-- .claude/commands/security-review.md -->
# Security Review

Review the recent changes for security issues:
1. Check for SQL injection / unparameterized queries
2. Verify auth checks on all new endpoints
3. Scan for hardcoded secrets or API keys
4. Check input validation and sanitization
5. Review error handling — no stack traces to client
6. Check CORS and rate limiting on public endpoints

Output a structured report: 🔴 CRITICAL → 🟡 WARNING → 🟢 INFO
```

### Essential Slash Commands to Create

|Command|Purpose|
|---|---|
|`/new-feature`|Full feature planning → approval → implement workflow|
|`/security-review`|Audit recent changes for vulnerabilities|
|`/review-pr`|Code quality review before PR|
|`/onboard`|Deep codebase exploration for new tasks|
|`/commit`|Smart commit with conventional commit message|
|`/doc`|Generate or update documentation|
|`/test`|Generate tests for a file or function|
|`/today`|Inject current date + active tasks context|
|`/debug`|Structured debugging workflow|
|`/load-context`|Initialize new chat with project state|

### Command File Locations

```
.claude/commands/           ← Team-shared (in git)
.claude/commands/personal/  ← Personal only (gitignored)
```

---

## 12. MCP — Model Context Protocol

> _"Running an MCP server is now as common as running a web server."_

### What MCP Does

MCP is a **standardized protocol** that lets AI agents connect to external systems — databases, APIs, SaaS tools, internal services — and use their capabilities as native tools. Instead of copy-pasting data into the chat, the agent can query it directly.

### MCP Architecture

```
Your Agent (Claude Code / Cursor)
    ↕ MCP Protocol
MCP Server (bridges to external system)
    ↕ API / SDK
External System (GitHub, Jira, PostgreSQL, Slack...)
```

### Configuring MCP in Claude Code

```json
// .mcp.json in project root
{
  "mcpServers": {
    "github": {
      "type": "url",
      "url": "https://api.github.com/mcp"
    },
    "linear": {
      "type": "url",
      "url": "https://mcp.linear.app/mcp"
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://localhost/mydb"]
    }
  }
}
```

### Common MCP Servers

|Server|What It Enables|
|---|---|
|**GitHub MCP**|Read issues, create PRs, review code, manage repos|
|**Linear MCP**|Read/create tickets, update status, link to PRs|
|**PostgreSQL MCP**|Query DB, inspect schema, run migrations safely|
|**Slack MCP**|Send messages, read channels, trigger workflows|
|**Filesystem MCP**|Scoped access to specific directories|
|**Brave/Tavily Search**|Web search within agent workflows|
|**XcodeBuildMCP**|Build, test, run iOS/macOS apps from agent|

### Powerful MCP Workflow Examples

**Issue → PR (Full Automation):**

```
"Read the Linear ticket LIN-482. Understand the requirements.
Explore the relevant codebase areas. Plan and implement the feature.
Write tests. Open a PR and link it back to the ticket."
```

**Database-Aware Development:**

```
"Check the current schema in the users table (use postgres MCP).
Design a migration to add email_verified column.
Show me the migration SQL before running it."
```

**Ticket Triage:**

```
"Review all open GitHub issues labeled 'bug'.
For each, explore the codebase and leave a comment with
what you think is causing it and a proposed fix approach."
```

### MCP Best Practices

- Keep MCP tool scopes **minimal** — don't give write access when read-only suffices
- Add sensitive MCP configs to `.mcp.local.json` and gitignore it
- Test MCP connections before long autonomous runs
- Combine MCP + Skills for domain-specific workflows (e.g., Jira MCP + `ticket-workflow` skill)

---

## 13. Persistent Notes & Memory Management

> _"You are the only one who remembers anything — so build systems to externalize that memory."_

### The Memory Problem

AI agents have **no memory between sessions**. Every new conversation starts from zero. This means:

- 20–30 minutes wasted re-explaining project structure each session
- Architectural decisions made in session 5 are unknown in session 6
- Consistent bad patterns repeat because the agent never "learned" your correction

### Memory Layers (From Persistent to Ephemeral)

|Layer|What Stores It|Persistence|
|---|---|---|
|**CLAUDE.md**|Rules, conventions, stack|Permanent (in git)|
|**plan.md**|Current task checklist|Per-feature|
|**docs/*.md**|Domain knowledge, patterns|Permanent (in git)|
|**CLAUDE.md updates**|Lessons learned|Permanent (in git)|
|**Session notes**|Decisions made this session|Per-session|
|**Conversation history**|`claude --resume`|Local machine|

### Building a Persistent Memory System

**The "Living Docs" Pattern:**

```
/docs
  architecture.md       ← System design decisions + ADRs
  patterns.md           ← Established code patterns with examples
  gotchas.md            ← Known traps, edge cases, anti-patterns
  integrations.md       ← Third-party API quirks and notes
  NEW_TASK_WORKFLOW.md  ← Task start procedure for the agent
```

**Session Notes Pattern:** At the end of each session, ask:

```
"Summarize what we built today, what decisions we made,
and what should go into CLAUDE.md for future sessions."
```

**The plan.md Pattern:**

```markdown
# Task: [Feature Name]
Status: IN PROGRESS

## Decisions Made
- Using JWT not sessions (simpler stateless architecture)
- Storing token in httpOnly cookie (security > convenience)

## Implementation Progress
- [x] Auth middleware
- [x] Login endpoint
- [ ] Logout + refresh
- [ ] Route protection

## Blocked By
- Need to decide on token expiry duration

## Next Session: Start Here
Resume from: Implementing logout endpoint in /src/api/auth/logout.ts
```

**Encode Lessons Immediately:** When you catch the agent making a repeated mistake, immediately update CLAUDE.md:

```
"Add this to CLAUDE.md under CRITICAL: Never use emailAddress — 
the Prisma schema uses `email` as the column name."
```

### Session Resumption

```bash
# Resume the most recent session
claude --resume

# Continue where you left off
claude --continue

# Start session with context priming
claude "First, review @CLAUDE.md and @plan.md. 
Here's where we left off: [summary]. 
Continue with: [next task]."
```

---

## 14. Context Rot — Detection & Fixes

> _"Context rot is when a long conversation causes the agent to contradict its earlier work, forget rules, or produce increasingly poor output."_

### Signs of Context Rot

- Agent starts ignoring rules from CLAUDE.md
- Responses become inconsistent with earlier architectural decisions
- Agent suggests solutions that conflict with established patterns
- Output quality noticeably degrades over the conversation
- Agent begins contradicting its own earlier statements
- Loops on the same error without new approaches

### Context Rot Prevention

- Keep conversations **under 8–10 messages** before resetting
- Use `/clear` aggressively — it's cheaper than bad code
- Start a **fresh session per feature/task**, not per day
- Write decisions to `plan.md` / docs before the context gets large
- Use **sub-agents** for isolated work (they start with fresh context)
- Short sessions + persistent written notes > long sessions with degrading context

### Context Rot Recovery

```bash
# Clear context entirely
/clear

# Or start fresh with a primed new session:
"Fresh start. Here's the full context you need:

Project: [name] | Stack: [tech]
Task: [specific task]
Relevant files: @[file1] @[file2]
Rules: @CLAUDE.md
Where we are: [2-sentence summary]

Now: [specific next action]"
```

### The /compact Command

Use `/compact` (Claude Code) to compress a long conversation into a summary while preserving key context — less aggressive than `/clear`.

---

## 15. Security, Quality & Production Readiness

> _"45% of AI-generated code contains security flaws. You are the security layer."_

### The Non-Negotiable Security Checklist

Before any code goes to production:

- [ ] No hardcoded API keys, passwords, or secrets anywhere
- [ ] All user inputs validated and sanitized (Zod, Joi, etc.)
- [ ] SQL queries use parameterized inputs — no string concatenation
- [ ] Auth checks on every protected endpoint
- [ ] Error responses don't expose stack traces or internal details
- [ ] CORS configured restrictively (not `*`)
- [ ] Rate limiting on all public-facing endpoints
- [ ] Environment variables documented in `.env.example`
- [ ] Dependencies audited (`npm audit` / `pip-audit`)
- [ ] No excessive permissions — principle of least privilege

### Security Review Prompts

```
"Review this code as an adversarial security engineer.
List any vulnerabilities by severity: CRITICAL / HIGH / MEDIUM / LOW."

"Check every endpoint in this file for missing authentication checks."

"Scan for any hardcoded credentials, tokens, or secrets."

"What are the injection risks in this database query?"

"How could a malicious user abuse this API endpoint?"
```

### Quality Standards for AI-Generated Code

**Always Request:**

- Tests written before or alongside implementation
- Error handling at every async boundary
- Input validation on all external data
- Type safety (no `any` in TypeScript)
- Meaningful variable/function names (not `data`, `result`, `thing`)

**Always Review:**

- Read the code — you own it whether you wrote it or not
- Understand the data flow, not just the happy path
- Test edge cases explicitly (empty arrays, null values, large inputs)
- Validate that the agent followed your architectural patterns
- Request a walkthrough of complex components for future maintainability

### The Self-Review Prompt

Add to every complex implementation prompt:

```
"Before returning your output, do a self-review pass:
1. Check for security issues
2. Verify error handling is complete
3. Confirm you followed the patterns in CLAUDE.md
4. List any assumptions you made that I should verify
Then return the implementation."
```

---

## 16. Git Hygiene for Vibe Coders

> _"Git is your safety net. Commit before every agent run."_

### The Golden Rules

1. **Commit before every agent run** that modifies files — your rollback checkpoint
2. **Commit after every working slice** — small, meaningful commits
3. **Never run autonomous mode on uncommitted work**
4. Ask the agent to **write commit messages** in conventional commits format
5. **Tag AI-generated commits** for audit trails: `feat(ai): ...`

### Branch Strategy

```bash
# One branch per feature/task for agent work
git checkout -b feat/user-authentication

# Agent works here...

# Review diff before merging
git diff main

# Use draft PRs for long-running agent tasks
gh pr create --draft --title "WIP: User Authentication"
```

### Parallel Agent Work with Git Worktrees

```bash
# Create isolated worktrees for parallel agent sessions
git worktree add ../project-feature-A feat/feature-A
git worktree add ../project-feature-B feat/feature-B

# Run agents independently in each worktree
cd ../project-feature-A && claude "implement feature A"
cd ../project-feature-B && claude "implement feature B"
```

### PR Review Gate

Every agent-opened PR must go through human review:

- Read the full diff — don't just merge because tests pass
- Verify architectural alignment with existing patterns
- Check for security issues (use your security checklist)
- Ensure documentation is updated if needed

---

## 17. Anti-Patterns & Failure Modes

### ❌ The God Prompt

**What:** Asking for an entire complex system in one prompt.  
**Result:** Works in early phases, becomes unstable at scale. Architectural decisions made by AI compound into hard-to-debug messes.  
**Fix:** Break into sub-tasks. Plan first. Review architecture before any code.

### ❌ The Passive Observer

**What:** Starting a 4-hour agent run and coming back to check the output.  
**Result:** Agent went down the wrong path on a flawed assumption 30 minutes in. You inherit 2000 lines of misaligned code.  
**Fix:** Active collaboration. Review every plan. Check in every 30–60 minutes on long runs.

### ❌ The Vague Error Loop

**What:** "It doesn't work" — agent makes random fixes, introduces new bugs, you loop for hours.  
**Result:** Compounding inconsistencies, time wasted, mounting frustration.  
**Fix:** Paste full errors + stack trace + expected vs. actual behavior. Constrain to "fix only this, don't touch anything else."

### ❌ Context Pollution

**What:** A 50-message conversation where the agent contradicts its own earlier decisions.  
**Result:** Inconsistent architecture, CLAUDE.md rules being ignored, degrading output quality.  
**Fix:** `/clear` every 8–10 messages. Write decisions to persistent docs before context grows.

### ❌ The Missing Test Trap

**What:** AI-generated code looks correct, passes a quick manual check, gets shipped.  
**Result:** Subtle flaws surface under production load — auth edge cases, race conditions, null pointer exceptions.  
**Fix:** Always request tests. Run them. Add edge case tests manually for all critical paths.

### ❌ Library Creep

**What:** Agent adds a new npm package every other feature.  
**Result:** Bundle bloat, 5 HTTP clients, 3 state managers, an unmaintainable collage of AI preferences.  
**Fix:** `"No new packages without asking"` in CLAUDE.md. Enforce every session.

### ❌ Architectural Amnesia

**What:** Agent doesn't know decisions made in previous sessions — rebuilds things inconsistently.  
**Result:** Multiple ways of doing the same thing, conflicting patterns, confused future developers.  
**Fix:** Persistent docs system. Encode all architectural decisions into CLAUDE.md and docs/ immediately.

### ❌ The Sycophancy Trap

**What:** Judging the agent by how it responds to you, not by the quality of the final PR.  
**Result:** Over-correcting the agent mid-work breaks its plan. "You're absolutely right!" sycophancy is a signal you're too in-the-loop.  
**Fix:** Set context, delegate, let it work, judge by the output. Trust the plan you approved.

---

## 18. Advanced Patterns & Power Tips

### The RIPER Workflow (Structured Development)

A disciplined multi-phase workflow for complex tasks:

|Phase|Agent Mode|What Happens|
|---|---|---|
|**R — Research**|Read-only|Explore codebase, understand current state|
|**I — Innovate**|Read-only|Generate multiple solution approaches|
|**P — Plan**|Read-only|Create detailed implementation plan|
|**E — Execute**|Full access|Implement (only after plan approval)|
|**R — Review**|Read-only|Audit output against plan and standards|

### Spec-Driven Development with AI

For production systems, write a spec before prompting:

```markdown
# Spec: User Authentication Feature

## Goals
- Allow users to sign in with email/password
- Persist sessions across browser restarts

## Non-Goals
- OAuth (phase 2)
- 2FA (phase 2)

## Acceptance Criteria
- [ ] Can create account with email + password
- [ ] Can log in and receive JWT
- [ ] Token persists in httpOnly cookie
- [ ] Rate limited to 5 attempts/IP/15min
- [ ] Password reset flow works end-to-end

## Constraints
- No new npm packages
- Must use existing Prisma user model
- Follow patterns in @src/api/users.ts
```

Then: `"Implement this spec. @spec-auth.md. Plan first."`

### The Exploration Sandbox Pattern

Keep experimental work organized:

```
/explorations
  [active-experiment]/
    README.md       ← Goal, hypotheses, current status
    iterations/     ← Code versions (_v1, _v2, _v3)
    output/         ← Results and findings
  ARCHIVE/
    completed_[name]/   ← Graduated to production
    abandoned_[name]/   ← Why it was abandoned
```

### Multi-Model Strategy (Portfolio Approach)

Use different models for different tasks:

- **Claude Opus**: Architecture decisions, complex reasoning, system design
- **Claude Sonnet**: Daily implementation, code review, refactoring
- **Local models** (Codestral, Qwen): Inline completions, sensitive codebases
- **Gemini**: Wireframe → code, multimodal reasoning, large codebase analysis

### GitHub Actions for Automated Agentic Workflows

```yaml
# .github/workflows/pr-claude-review.yml
name: Claude Code Review
on: [pull_request]
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Claude Security Review
        run: |
          claude -p "Review this PR diff for security issues.
          Use @CLAUDE.md for context. Output CRITICAL/WARNING/INFO report."
```

Other useful GHA patterns:

- Monthly docs sync: reviews last month's commits and checks docs alignment
- Weekly code quality: reviews random directories and auto-fixes issues
- Biweekly dependency audit: safe updates with test verification
- Ticket triage: auto-analyzes new issues and leaves investigation comments

### Headless / Scripted Agent Mode

```bash
# Run Claude Code non-interactively from a script
claude -p "Generate boilerplate for a new API endpoint: $ENDPOINT_NAME
Follow @CLAUDE.md conventions. Output to src/api/$ENDPOINT_NAME.ts"

# Combine with GitHub CLI for full automation
gh issue list --label "bug" | while read issue; do
  claude -p "Read GitHub issue #$issue and leave a triage comment with root cause analysis"
done
```

### The Data-Driven CLAUDE.md Flywheel

Use session history to continuously improve agent performance:

```bash
# Analyze recent Claude Code sessions for patterns
query-claude-logs --since 5d | claude -p "
What are the most common errors and blockers?
What should be added to CLAUDE.md to prevent them?
Output as bullet points ready to paste into CLAUDE.md."
```

---

## 19. Session Checklists

### ✅ Before You Start (Pre-Session)

- [ ] CLAUDE.md is up to date with latest conventions and lessons
- [ ] Clean git commit made (your rollback checkpoint)
- [ ] Task is clearly scoped — written down, not just in your head
- [ ] Wireframe or spec created if the task is complex
- [ ] Fresh context window / new session started
- [ ] Relevant files and docs identified to reference
- [ ] plan.md updated with where you left off (if continuing)

### 🔄 During the Session (Active Work)

- [ ] Started with a context priming prompt (stack + task + files)
- [ ] Got a plan **before** any code was written
- [ ] Reviewed and approved the plan
- [ ] Working in small, reviewable increments
- [ ] Committing after each working feature slice
- [ ] Actively course-correcting wrong paths — not passively watching
- [ ] Context still clean (< 8–10 messages since last /clear)
- [ ] New patterns/decisions encoded in plan.md as they're made

### 🚀 Before You Ship (Pre-Deploy)

- [ ] Read the generated code — you own it
- [ ] Tests written and all passing
- [ ] No hardcoded secrets or API keys
- [ ] Auth checks on all protected routes
- [ ] Input validation on all external data
- [ ] Error handling present and appropriate (no exposed stack traces)
- [ ] TypeScript strict — no `any` types left
- [ ] Linter + type checker clean
- [ ] Tested edge cases: empty inputs, invalid data, concurrent access
- [ ] Security review done (at minimum: injection, auth, secrets)
- [ ] Diff reviewed before merging PR

### 🔁 After the Session (Session Close)

- [ ] CLAUDE.md updated with new patterns and lessons
- [ ] plan.md updated with what's done and what's next
- [ ] Architecture decisions documented in docs/
- [ ] Session summary written for next session's context priming
- [ ] All work committed with meaningful messages

---

## 20. Quick Reference Cheat Sheet

### Essential Commands

|Command|What It Does|
|---|---|
|`claude --resume`|Resume the most recent session|
|`claude --continue`|Continue the previous conversation|
|`claude -p "..."`|Headless/scripted mode|
|`/clear`|Reset context window|
|`/compact`|Compress conversation to summary|
|`/hooks`|Interactive hook configuration UI|
|`Shift+Tab` × 2|Enter Plan Mode (Claude Code)|

### The Power Prompt Stack

```
1. "Review @CLAUDE.md first. List which rules apply."
2. "Create a plan. Do NOT write code until I approve."
3. "Self-review before returning. List issues found."
4. "Fix ONLY this. Don't touch anything else."
5. "List 3 hypotheses. No changes yet."
6. "Walk me through what you built so I can maintain it."
```

### Context Rot Signals → Action

|Signal|Action|
|---|---|
|Agent ignoring CLAUDE.md rules|`/clear` → re-prime with @CLAUDE.md|
|Contradicting earlier decisions|Write decision to plan.md → new session|
|Output quality degrading|`/compact` or `/clear`|
|Looping on same error|New session with precise error context|
|Agent going off-scope|"Stop. Let's reset. The only task is: [X]"|

### File Structure Reference

```
project/
├── CLAUDE.md                    ← Agent constitution (always loaded)
├── plan.md                      ← Current task checklist
├── .mcp.json                    ← MCP server config
├── docs/
│   ├── architecture.md          ← System design + ADRs
│   ├── patterns.md              ← Established code patterns
│   └── gotchas.md               ← Known traps and edge cases
├── mocks/                       ← UI wireframes for agent reference
└── .claude/
    ├── settings.json            ← Hooks + permissions
    ├── settings.local.json      ← Personal overrides (gitignored)
    ├── agents/                  ← Custom agent definitions
    │   └── code-reviewer.md
    ├── commands/                ← Slash commands (team-shared)
    │   ├── new-feature.md
    │   ├── security-review.md
    │   └── personal/            ← Personal commands (gitignored)
    ├── skills/                  ← Auto-activated domain skills
    │   ├── react-patterns/SKILL.md
    │   └── api-design/SKILL.md
    └── rules/                   ← Modular rule files
        ├── code-style.md
        └── security.md
```

### Mindset Reminders

> "You're not vibing — you're doing rigorous software engineering with a powerful assistant."

> "Start every complex feature the same way: explore → plan → approve → implement."

> "Every architectural decision the AI makes for you is technical debt you might have to pay back."

> "The agent is a brilliant amnesiac. You are the memory. Externalize everything."

> "Your 10% judgment is worth 1000x the code you used to write manually."

---

_Built from community best practices, real-world case studies, and production experience · Feb 2026_  
_Tools: Claude Code · Cursor · Windsurf · GitHub Copilot · Replit · MCP · CrewAI_