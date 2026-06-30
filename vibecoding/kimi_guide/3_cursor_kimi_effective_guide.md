
 I'll break this down into **actionable, tool-agnostic workflows** you can implement today, with specific examples for your setup (Cursor-focused since that's what you're using, but portable everywhere).

---

## 1. SUB-AGENTS + ORCHESTRATION

### What It Actually Means

**Sub-agents = Specialized modes/personas**, not separate tools. In Cursor, you simulate this by:
- Switching between **Ask**, **Agent**, and **Manual** modes strategically
- Using **different system prompts** (rules) for different phases
- Creating **skill files** that act like "modes"

**Orchestrator = You or a master skill** that decides which mode to use when.

### The Pattern: Divide & Conquer

```
┌─────────────────────────────────────┐
│         ORCHESTRATOR (You)          │
│  "Build user authentication feature" │
└─────────────┬───────────────────────┘
              │
    ┌─────────┼─────────┐
    ▼         ▼         ▼
┌───────┐ ┌───────┐ ┌───────┐
│Research│ │ Code  │ │ Review│
│ Agent  │ │ Agent │ │ Agent │
└────┬───┘ └───┬───┘ └───┬───┘
     │         │         │
     ▼         ▼         ▼
  Find      Write      Check
  similar   the        security
  code      feature    & tests
```

### How to Implement in Cursor (Today)

**Option A: Manual Orchestration (Recommended to start)**

```markdown
# Your workflow in Cursor:

Step 1: Research Phase
- Switch to: Ask mode (or create .cursorrules with research persona)
- Prompt: "Find all authentication-related code in this codebase. 
          List files, patterns used, and security considerations."
- Output: Copy key findings to NOTES.md

Step 2: Code Phase  
- Switch to: Agent mode
- Prompt: "Implement OAuth2 Google login. Use patterns from NOTES.md 
          research section. Follow existing error handling."
- Output: Code written

Step 3: Review Phase
- Switch to: Ask mode (review persona)
- Prompt: "Review this OAuth implementation for:
          1. Security vulnerabilities
          2. Test coverage gaps
          3. Consistency with codebase patterns"
- Output: Fix list → back to Agent mode
```

**Option B: Skill-Based Orchestration (Advanced)**

Create separate skill files that act as sub-agents:

```markdown
// .cursor/skills/research-agent.md
---
name: research-agent
description: Deep codebase analysis. Use when exploring unfamiliar code.
mode: ask
---

You are a Research Agent. Your job is to explore code, not write it.

Process:
1. Search for relevant files using keywords
2. Read key functions and understand data flow
3. Identify patterns, conventions, and pitfalls
4. Output structured findings:
   - Files involved
   - Key functions/classes
   - Dependencies
   - Security considerations
   - Recommended approach

Never write code. Only analyze and report.
```

```markdown
// .cursor/skills/code-agent.md  
---
name: code-agent
description: Implementation mode. Use when writing new features.
mode: agent
---

You are a Code Agent. Your job is to write production-ready code.

Process:
1. Read NOTES.md for context
2. Implement feature following existing patterns
3. Add tests for new functionality
4. Run build/lint and fix errors
5. Update TODO.md with progress

Always verify your work runs before finishing.
```

```markdown
// .cursor/skills/review-agent.md
---
name: review-agent
description: Quality assurance. Use before committing code.
mode: ask
---

You are a Review Agent. Find issues in code.

Checklist:
- [ ] Security: No secrets, proper validation, injection protection
- [ ] Performance: N+1 queries, unnecessary loops, memory leaks
- [ ] Reliability: Error handling, edge cases, race conditions
- [ ] Maintainability: Clear naming, appropriate abstraction, comments
- [ ] Testing: Coverage for happy path and edge cases

Output: Critical issues (must fix), Warnings (should fix), Suggestions (nice to have)
```

**How to use:**
```
In Cursor chat:
"/research-agent find authentication patterns"
→ Research happens, you get structured output

Then:
"/code-agent implement Google OAuth using research findings"  
→ Code gets written

Then:
"/review-agent check the OAuth implementation"
→ Review happens
```

---

## 2. AGENTIC MEMORY (Structured Note-Taking)

### The File Structure

```
project-root/
├── .ai/                          # AI workspace (gitignored or committed)
│   ├── memory/                   # Persistent context
│   │   ├── global/              # Cross-project knowledge
│   │   │   ├── LESSONS.md       # What you've learned (long-term)
│   │   │   └── PATTERNS.md      # Reusable architectures
│   │   └── sessions/            # Per-task memory
│   │       ├── 2024-01-15_auth-refactor/
│   │       │   ├── TODO.md      # Task breakdown
│   │       │   ├── NOTES.md     # Decisions & discoveries
│   │       │   └── CONTEXT.md   # Relevant code references
│   │       └── 2024-01-20_api-optimization/
│   │           ├── TODO.md
│   │           └── NOTES.md
│   └── skills/                  # Your portable skills
└── src/                         # Your actual code
```

### When to Ask for Notes (The Trigger Points)

| Moment | Action | What to Capture |
|--------|--------|-----------------|
| **Start of task** | Read existing TODO.md | Load context, understand state |
| **Every 15-20 min** | "Update TODO.md" | Check off done, add new subtasks discovered |
| **After error/debug** | "Append to NOTES.md" | What failed, why, solution |
| **Before switching modes** | "Summarize progress" | Handoff notes for next agent |
| **End of session** | "Compact to LESSONS.md" | Extract reusable knowledge |
| **Before commit** | "Update CONTEXT.md" | Link commits to decisions |

### The Compact Workflow

```markdown
# Session lifecycle:

1. START: Create .ai/memory/sessions/YYYY-MM-DD_task-name/
   
2. INIT: Cursor reads/creates TODO.md with your goal

3. WORK: Every interaction, Cursor updates NOTES.md with:
   - What was attempted
   - What worked
   - What failed
   - Open questions

4. PAUSE: "Summarize current state for resumption"
   → Cursor writes checkpoint to NOTES.md

5. RESUME: Cursor reads TODO.md + NOTES.md, continues

6. DONE: "Extract lessons from this session"
   → Cursor appends to .ai/memory/global/LESSONS.md
   → Archive session folder (or delete if pure implementation)
```

### Example TODO.md Evolution

```markdown
<!-- Start -->
# OAuth Implementation

## Goal
Add Google OAuth2 login to web app

## Tasks
- [ ] Research existing auth patterns
- [ ] Set up OAuth2 library
- [ ] Implement login endpoint
- [ ] Add session management
- [ ] Write tests
- [ ] Update documentation

## Context
- Using Node.js/Express
- Existing user model in src/models/User.ts
```

```markdown
<!-- After 30 min -->
# OAuth Implementation

## Goal
Add Google OAuth2 login to web app

## Tasks
- [x] Research existing auth patterns
  - Found: JWT in src/middleware/auth.js
  - Pattern: accessToken + refreshToken
- [ ] Set up OAuth2 library  ← CURRENT
  - Decided: use passport-google-oauth20
- [ ] Implement login endpoint
- [ ] Add session management
- [ ] Write tests
- [ ] Update documentation

## Blockers
- Need Google Client ID from env
- Unclear: how to handle existing password users

## Decisions
- Use JWT for consistency with existing auth
- Store googleId in User model (new field)
```

```markdown
<!-- End of session -->
# OAuth Implementation - COMPLETED

## Summary
Implemented Google OAuth with JWT, merged to main

## Key Decisions
- passport-google-oauth20 over manual implementation
- Added googleId field to User model
- Reused existing JWT middleware

## Lessons (copy to global LESSONS.md)
- Always check for existing auth middleware first
- OAuth state parameter prevents CSRF
- Test with real Google credentials in staging

## Follow-up
- Add Microsoft OAuth (similar pattern)
- Consider OAuth for mobile apps (different flow)
```

---

## 3. SELF-IMPROVEMENT SKILLS

### When to Ask for Self-Improvement

| Trigger | Action | Output |
|---------|--------|--------|
| **Weekly** | "Review last week's sessions" | Update PATTERNS.md with new reusable approaches |
| **After 3 similar tasks** | "Generalize this workflow" | Create new skill file |
| **When stuck repeatedly** | "Analyze failure pattern" | Update CONSTRAINTS.md with new guardrails |
| **Project milestone** | "Retrospective on AI collaboration" | Improve orchestration workflow |
| **New tool/version** | "Adapt skills for [new tool]" | Port skills to new format |

### Incremental Improvement Process

```markdown
# The Improvement Loop

1. OBSERVE: Notice friction
   "I keep having to re-explain the testing pattern"

2. EXTRACT: Generalize from specific
   "Create skill: testing-pattern-nodejs"

3. VALIDATE: Test in next task
   "Use /testing-pattern-nodejs for new feature"

4. REFINE: Update based on usage
   "Add section on mocking database"

5. DISTRIBUTE: Make available
   "Copy to global skills library"
```

### Self-Improvement Skill Example

```markdown
// .cursor/skills/improve-workflow.md
---
name: improve-workflow
description: Analyze recent work and suggest skill/rule improvements
---

# Workflow Improvement Analyzer

## When to Run
- After completing 3+ similar tasks
- When feeling repetitive friction
- Weekly retrospective
- Before starting new project phase

## Analysis Steps

1. Read recent session NOTES.md files
2. Identify patterns:
   - Repeated explanations (missing skill?)
   - Frequent errors (missing constraint?)
   - Slow tasks (need better orchestration?)
   - Successful patterns (generalize to skill?)

3. Propose improvements:
   - New skill files needed
   - Updates to existing skills
   - New rules/constraints
   - Process changes

4. Implementation:
   - Draft new skill content
   - Show diff of proposed changes
   - Explain rationale

## Output Format

### Friction Points Found
1. [Description] → [Proposed fix]

### New Skills Suggested
- `skill-name.md`: [Purpose]

### Skill Updates
- `existing-skill.md`: [Changes]

### Rule Updates  
- `.cursorrules`: [Additions]
```

### Usage

```
In Cursor:
"/improve-workflow analyze last week"

Output:
---
Friction Points Found:
1. Repeatedly explaining React component structure → Create skill: react-component-scaffold

2. Forgetting to run tests before committing → Add rule: pre-commit test check

New Skills Suggested:
- react-component-scaffold.md: Generate component + story + test boilerplate

Skill Updates:
- code-agent.md: Add "Run tests" before "Mark complete"

Implementation:
[Draft content shown]
---
```

---

## PUTTING IT ALL TOGETHER: Your Daily Workflow

### Morning Setup (2 minutes)

```bash
# In terminal
mkdir -p .ai/memory/sessions/$(date +%Y-%m-%d)_feature-name
touch .ai/memory/sessions/$(date +%Y-%m-%d)_feature-name/TODO.md
```

In Cursor:
```
"Read .ai/memory/global/LESSONS.md for relevant patterns, 
 then create TODO.md for today's goal: [describe feature]"
```

### During Work (Continuous)

```
You: Implement the login form
Cursor: [writes code]
You: "Update TODO.md and run tests"
Cursor: [updates progress, runs tests, reports]

You: [tests fail]
You: "Debug this error, append solution to NOTES.md"
Cursor: [fixes, documents what worked]

You: [stuck on design decision]
You: "/research-agent find how other projects handle OAuth UI"
Cursor: [researches, reports options]
You: "Record decision in NOTES.md"
```

### End of Session (5 minutes)

```
"Compact session to LESSONS.md:
 - What worked well?
 - What was slow/frustrating?
 - What should we automate next time?"
```

### Weekly (15 minutes)

```
"/improve-workflow analyze this week's sessions"
→ Update skills based on patterns found
```

---

## ANSWERING YOUR SPECIFIC QUESTIONS

| Question | Answer |
|----------|--------|
| **Separate folder for notes?** | Yes: `.ai/memory/sessions/YYYY-MM-DD_task/` for active, `.ai/memory/global/` for permanent |
| **When to ask for notes?** | Start (read), every 15-20min (update), errors (append), end (compact), mode switches (summarize) |
| **Self-improve when?** | Weekly, after 3 similar tasks, when stuck repeatedly, at milestones |
| **Sub-agents = sub-skills?** | Yes. Skills with specific personas/modes. Cursor doesn't have native sub-agents, so skills simulate them |
| **Orchestrator vs Cursor modes?** | You are the orchestrator. Cursor modes (Ask/Agent) are your tools. Skills define which mode to use when |

---

## STARTER KIT: Copy These Files

```markdown
// .cursorrules (your master orchestrator)
---
name: master-orchestrator
description: Always loaded. Routes to appropriate skills.
---

You are the Master Orchestrator. Your job is to manage context and delegate.

## On Every Interaction:
1. Check for TODO.md in current session folder
2. If not exists, ask: "What are we working on?"
3. If exists, read it to understand state

## Available Skills (invoke with /skill-name):
- /research-agent: Deep codebase analysis
- /code-agent: Implementation mode  
- /review-agent: Quality checks
- /improve-workflow: Self-improvement

## Memory Management:
- Update TODO.md after significant progress
- Append discoveries to NOTES.md immediately
- Compact to LESSONS.md at session end

## Always:
- Run build/test before claiming success
- Ask before destructive operations
- Keep responses concise, structured
```

```markdown
// .ai/memory/global/LESSONS.md (start empty, grows over time)
# Engineering Lessons

## Authentication
- Always reuse existing JWT middleware
- OAuth state parameter required for CSRF protection
- Store provider ID (googleId) separately from email

## Performance
- N+1 queries: always check with EXPLAIN ANALYZE
- Redis for sessions, not database
- Cache invalidation: use versioning, not deletion

## Cursor/AI Collaboration
- Research phase saves 50% debugging time
- Explicit TODO.md prevents scope creep
- Review agent catches security issues I miss
```

This system grows smarter the more you use it. The skills become your institutional knowledge, portable to any tool.