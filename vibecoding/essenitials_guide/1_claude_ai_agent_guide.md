
# Effective AI-Assisted Coding with Claude Code

> Practical tips, prompts, workflows, and configs. No fluff.

---

## 1. Mental Model First

Claude Code is not a search engine or a autocomplete. Treat it like a **senior engineer pair-programmer who has full context of your codebase** — one who can read files, run commands, edit code, and reason about architecture. The better you communicate intent, the better the output.

---

## 2. Project Setup & Configuration

### CLAUDE.md — Your Most Important File

Place a `CLAUDE.md` in your project root. Claude Code reads this automatically at session start.

```markdown
# Project: MyApp

## Stack
- Next.js 14 (App Router), TypeScript, Tailwind, Prisma + PostgreSQL

## Conventions
- Components: PascalCase, colocate in `components/<feature>/`
- Server actions in `app/actions/`, prefixed with verb (e.g. `createUser`)
- Zod schemas in `lib/validations/`
- Always use `cn()` from `lib/utils` for className merging
- No `any` types — use `unknown` + narrowing

## Commands
- Dev: `pnpm dev`
- Test: `pnpm test` (Vitest)
- Lint: `pnpm lint`
- DB migrate: `pnpm db:migrate`

## Do NOT
- Never edit generated files in `prisma/client/`
- Don't use default exports for utilities
- Don't add `console.log` to production code
```

The more precise this file, the less you correct Claude mid-session.

### `.claudeignore`

Tell Claude what to skip (like `.gitignore`):

```
node_modules/
.next/
dist/
*.lock
coverage/
```

---

## 3. Prompting Patterns That Actually Work

### Give Context + Goal + Constraints in one shot

❌ Bad: `"Add authentication"`  
✅ Good:

```
Add email/password auth using next-auth v5 (app router).
- Use the existing User model in prisma/schema.prisma
- Store sessions in DB (already have Session model)
- Protect /dashboard and all routes under /app
- Redirect unauthenticated users to /login
- Don't touch the existing Google OAuth config
```

### Use "Explain then do" for risky changes

```
Before making changes, explain your plan for refactoring 
the auth middleware. I'll approve before you edit any files.
```

### Scope your requests

```
Only modify files in src/components/checkout/.
Don't touch the cart store or API routes.
```

### Ask for options when unsure

```
What are 2-3 approaches to handle optimistic UI updates here?
Briefly pros/cons each. I'll pick one then you implement.
```

### Iterative debugging prompt

```
The test `user.test.ts > should create user` is failing.
Here's the error: [paste error]
1. Read the test file
2. Read the relevant source files
3. Hypothesize what's wrong
4. Fix it — only the minimal change needed
```

---

## 4. Workflow Patterns

### Feature Development Loop

```
1. Write a failing test (or ask Claude to write one based on spec)
2. Prompt: "Make this test pass without over-engineering"
3. Review the diff
4. Prompt: "Now refactor for readability, don't change behavior"
5. Run tests, commit
```

### Bug Fix Loop

```
1. Paste error + stack trace
2. "Read [file]. Here's the bug report. Diagnose before fixing."
3. Review diagnosis
4. "Fix only this issue. Don't refactor anything else."
```

### Code Review Mode

```
Review src/services/payment.ts for:
- Security issues
- Edge cases not handled
- Anything that will break at scale
Be specific — line numbers and concrete suggestions only.
```

### Pre-commit Checklist Prompt

```
Before I commit this feature, check:
1. Are there any unhandled promise rejections?
2. Any hardcoded values that should be env vars?
3. Missing input validation?
4. Any obvious N+1 query problems?
```

---

## 5. Claude Code-Specific Tips

### Slash Commands to Know

|Command|Use|
|---|---|
|`/clear`|Wipe context, start fresh (do this between unrelated tasks)|
|`/compact`|Summarize conversation to save context window|
|`/memory`|View/edit what Claude remembers about your project|
|`/cost`|Check token usage for session|
|`/model`|Switch between Sonnet/Opus mid-session|

### Use Opus for architecture, Sonnet for implementation

- Complex design decisions, reviewing large codebases → **Opus**
- Writing boilerplate, fixing bugs, writing tests → **Sonnet** (faster + cheaper)

### Let Claude run commands

Don't copy-paste terminal output manually. Claude Code can run:

```
Run `pnpm test -- --reporter=verbose` and fix any failing tests
```

```
Run the dev server, then hit /api/users with curl and debug 
why it's returning 500
```

### Multi-file tasks — be explicit

```
Rename the `UserProfile` component to `ProfileCard` everywhere:
- Update the component file and its test
- Update all imports across the codebase
- Update the Storybook story if one exists
```

---

## 6. Context Management

Context window is finite. Manage it actively.

- **Start fresh sessions per feature/task** — don't let one session drag across unrelated work
- **Use `/compact`** when a session gets long but you want to continue
- **Pin key files explicitly**: "Always keep `lib/types.ts` in context"
- **Summarize at checkpoints**: "Summarize what we've built so far in 5 bullets" — paste that into new sessions as a quick ramp-up

---

## 7. What to Delegate vs. What to Own

### Delegate freely

- Boilerplate (CRUD, API routes, form schemas)
- Test writing (unit + integration)
- Refactoring with clear rules ("extract this into a custom hook")
- Documentation and JSDoc
- Migration scripts
- Regex and data transformation logic
- Debugging with a specific error in hand

### Keep ownership of

- Core data model decisions
- Security-sensitive logic (review, don't just accept)
- Performance-critical algorithms (benchmark yourself)
- Business logic that encodes domain rules
- Final review of every diff before commit

---

## 8. Prompts Cheat Sheet

```bash
# Scaffold
"Create a [feature] using [stack]. Follow conventions in CLAUDE.md."

# Test-first
"Write Vitest unit tests for [function]. Cover happy path, edge cases, and error states."

# Strict refactor
"Refactor [file] for readability. No behavior changes. Tests must still pass."

# Debug
"Diagnose this error: [error]. Read [file]. Explain root cause then fix minimally."

# Architecture
"I need to add [feature]. What's the cleanest approach given our current structure? 
Show me a file/folder plan before writing any code."

# Audit
"Audit [file] for security issues. Be specific about line numbers and attack vectors."

# Explain
"Explain what [function/module] does. Assume I'm familiar with the stack but new to this code."

# Undo safety
"What's the minimal, reversible change to add [feature]? 
I want to be able to revert it in one git commit."
```

---

## 9. Red Flags to Watch For

- **Claude changes more than asked** → Add "minimal change only" and scope constraints
- **Hallucinated APIs or packages** → Ask it to verify with `ls node_modules/<pkg>` or check docs
- **Confident but wrong** → For anything critical, prompt: "How confident are you? What could go wrong?"
- **Long sessions degrading quality** → `/compact` or start a new session
- **Breaking tests silently** → Always prompt to run tests after edits

---

## 10. Power User Config

### Shell alias for quick context injection

```bash
alias cc='claude --context CLAUDE.md'
```

### Template for new task sessions

Start every new Claude Code session with:

```
Context: [1-2 sentence project description]
Current task: [specific goal]
Relevant files: [list 2-4 key files]
Constraints: [any do-nots]
```

This 20-second habit dramatically improves first-response quality.