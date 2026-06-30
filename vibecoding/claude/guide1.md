
# 🎯 Vibe Coding Best Practices

## Effective AI-Assisted Development with Cursor & Claude Code

---

## 🧠 Core Philosophy

**Vibe coding** isn't about being lazy—it's about **thinking in outcomes** while letting AI handle implementation details. You're the architect and director; the AI is your rapid execution engine.

### The Golden Rule

> "Think clearly, context richly, iterate quickly."

---

## 📝 Persistent Note-Taking System

### Essential Files to Maintain

#### 1. **`TODO.md`** - Your Living Roadmap

```markdown
# TODO

## 🔴 Critical
- [ ] Fix authentication bug in login flow
- [ ] Add error handling to payment processor

## 🟡 In Progress
- [x] Set up database schema
- [ ] Implement user profile endpoint (50% done)

## 🟢 Next Up
- [ ] Add email notifications
- [ ] Create admin dashboard

## 💭 Ideas / Backlog
- [ ] Add dark mode
- [ ] Implement caching layer
```

**Why it matters:** AI can read this file and understand what's done, what's pending, and what context to carry forward.

---

#### 2. **`CONTEXT.md`** - The Project Brain

```markdown
# Project Context

## What This Is
A task management SaaS for remote teams with real-time collaboration.

## Tech Stack
- Frontend: React 18 + TypeScript + Tailwind
- Backend: Node.js + Express + PostgreSQL
- Auth: JWT + refresh tokens
- Deployment: Vercel (frontend) + Railway (backend)

## Key Decisions
- **2024-02-10:** Chose PostgreSQL over MongoDB for relational data integrity
- **2024-02-08:** Using JWT instead of sessions for stateless auth

## Current Architecture
- `/frontend` - React app
- `/backend` - Express API
- `/shared` - Shared TypeScript types
- Database runs on Railway, migrations via Prisma

## Active Patterns
- All API routes follow RESTful conventions
- Error handling uses custom ErrorHandler middleware
- Frontend state management via Zustand (not Redux)
```

**Why it matters:** This prevents AI from making assumptions. It knows your stack, your patterns, your reasoning.

---

#### 3. **`LESSONS.md`** - Mistakes & Wisdom

```markdown
# Lessons Learned

## 2024-02-12
### ❌ What Went Wrong
- AI generated a complex auth middleware that broke existing routes
- **Root cause:** Didn't specify backward compatibility requirement

### ✅ What Worked
- Breaking the auth refactor into 3 smaller prompts worked perfectly
- Asking AI to "explain the changes before implementing" caught issues early

### 💡 Insight
Always specify: "maintain backward compatibility" when refactoring

## 2024-02-10
### ❌ What Went Wrong
- Database migration failed in production
- **Root cause:** Didn't test migration in staging first

### ✅ Solution
Created `migration-checklist.md` - now follow it religiously
```

**Why it matters:** You compound learning. Each mistake becomes institutional knowledge.

---

#### 4. **`CONVENTIONS.md`** - Your Code Style Guide

````markdown
# Code Conventions

## File Naming
- Components: PascalCase (`UserProfile.tsx`)
- Utilities: camelCase (`formatDate.ts`)
- Constants: UPPER_SNAKE_CASE (`API_BASE_URL.ts`)

## Code Style
- Use functional components (no class components)
- Prefer `const` over `let`
- Always use TypeScript strict mode
- Max function length: ~50 lines (refactor if longer)

## API Design
- Use plural nouns: `/api/users`, `/api/tasks`
- Versioning: `/api/v1/...`
- Status codes: 200 (success), 201 (created), 400 (bad request), 401 (unauthorized), 500 (server error)

## Error Handling
```typescript
try {
  // operation
} catch (error) {
  logger.error('Context here', error);
  throw new AppError('User-friendly message', 500);
}
````

## Testing

- Unit tests: `*.test.ts`
- Integration tests: `*.integration.test.ts`
- Minimum 80% coverage for business logic

```

**Why it matters:** AI will match your style without you repeating it every time.

---

## 🎯 Effective Prompting Strategies

### 1. **Start with Context, End with Action**

❌ **Bad:**
```

"Add authentication"

```

✅ **Good:**
```

I need to add JWT-based authentication to my Express app.

Context:

- We're using TypeScript
- Database is PostgreSQL with Prisma ORM
- Already have user model with email/password fields
- Frontend will send credentials to /api/auth/login

Please:

1. Create auth middleware that validates JWT tokens
2. Add login endpoint that returns access + refresh tokens
3. Add token refresh endpoint
4. Include proper error handling

Follow conventions in CONVENTIONS.md

```

---

### 2. **Iterative Refinement > Big Bang**

**Bad approach:** "Build the entire feature"

**Good approach:**
1. "Create the database schema for user posts"
2. "Add API endpoint to create a post"
3. "Add validation and error handling"
4. "Add tests for the post creation endpoint"

Each step builds on the last. Easier to review, easier to fix.

---

### 3. **Specify What NOT to Change**

```

Refactor the user service to use async/await instead of promises.

IMPORTANT:

- DO NOT modify the UserController
- DO NOT change the existing API contracts
- KEEP the current error handling pattern
- MAINTAIN backward compatibility

```

---

### 4. **Request Explanations Before Implementation**

```

Before implementing, please:

1. Explain your approach
2. Identify potential edge cases
3. List any breaking changes

Then implement if I approve.

````

This catches issues before they're coded.

---

## 🔄 Workflow Patterns

### The Session Starter Ritual

Every coding session:
1. **Update `TODO.md`** with what you're tackling
2. **Review `CONTEXT.md`** to refresh architecture
3. **Check `LESSONS.md`** for relevant past mistakes
4. **Start prompting** with full context

### The Context Handoff Pattern

When switching between AI tools or sessions:

```markdown
# Session Handoff

## What I Just Did
- Implemented user authentication with JWT
- Added login/logout endpoints
- Created auth middleware

## Current State
- All tests passing
- Ready to deploy to staging
- BUT: Need to add rate limiting to login endpoint

## Next Steps
1. Add rate limiting (use express-rate-limit)
2. Test rate limiting
3. Update API documentation

## Files Modified
- `/backend/src/middleware/auth.ts`
- `/backend/src/routes/auth.ts`
- `/backend/src/controllers/authController.ts`
````

Save this in `HANDOFF.md` or at the top of `TODO.md`.

---

## 🧩 Sub-Agent / Orchestration Patterns

### Pattern 1: Specialized Agents

Create role-specific prompts:

**`/prompts/backend-agent.md`**

```markdown
You are a backend specialist focusing on:
- Node.js/Express best practices
- Database optimization
- Security (SQL injection, XSS, CSRF prevention)
- API design patterns

Always consider:
- Performance implications
- Security vulnerabilities
- Error handling
- Logging

Refer to CONVENTIONS.md for our patterns.
```

**`/prompts/frontend-agent.md`**

```markdown
You are a frontend specialist focusing on:
- React/TypeScript best practices
- Component architecture
- State management
- Accessibility (a11y)
- Performance (lazy loading, memoization)

Always consider:
- Mobile responsiveness
- Browser compatibility
- Loading states
- Error boundaries

Refer to CONVENTIONS.md for our patterns.
```

**Usage:** Reference these when working on specific layers:

```
@backend-agent.md - I need to optimize this database query...
```

---

### Pattern 2: The Review Agent

**`/prompts/code-reviewer.md`**

```markdown
You are a senior code reviewer. Review code for:

1. **Correctness:** Does it work? Any bugs?
2. **Security:** Any vulnerabilities?
3. **Performance:** Any bottlenecks?
4. **Maintainability:** Is it readable? Well-structured?
5. **Testing:** Are there adequate tests?

Provide:
- 🟢 What's good
- 🟡 Suggestions for improvement
- 🔴 Critical issues that must be fixed

Be constructive, not pedantic.
```

**Usage:** After implementing a feature:

```
@code-reviewer.md - Please review the auth implementation in /backend/src/auth/
```

---

### Pattern 3: The Documentation Agent

**`/prompts/documenter.md`**

```markdown
You are a technical writer. Create documentation that:

1. Explains WHAT it does (high-level)
2. Explains WHY decisions were made
3. Shows HOW to use it (examples)
4. Lists edge cases and gotchas

Format:
- Use clear headings
- Include code examples
- Add inline comments for complex logic
- Create API documentation for endpoints

Target audience: Developers who didn't write this code.
```

---

## 🎨 Advanced Techniques

### 1. **The Context File Trick**

For complex features, create a dedicated context file:

**`/context/payment-flow.md`**

```markdown
# Payment Flow Context

## User Journey
1. User clicks "Upgrade to Pro"
2. Redirected to checkout page
3. Enters payment details (Stripe)
4. On success: upgrade account, send confirmation email
5. On failure: show error, log to Sentry

## Technical Flow
- Frontend: React Checkout component
- Backend: `/api/payments/create-session` (creates Stripe session)
- Webhook: `/api/webhooks/stripe` (handles payment confirmation)
- Background job: Send email via SendGrid

## Edge Cases
- What if webhook arrives before user returns? ✅ Handled
- What if user pays twice? ✅ Idempotency key prevents duplicate charges
- What if email fails to send? ✅ Queued for retry (3 attempts)

## Known Issues
- None currently

## Testing
- Use Stripe test cards: 4242 4242 4242 4242
- Test webhook locally: use Stripe CLI
```

Then reference it: `@payment-flow.md - implement the checkout component`

---

### 2. **The Diff Review Pattern**

After AI makes changes:

```
Please show me:
1. A summary of what changed
2. Why each change was necessary
3. Any potential side effects

Then I'll review before we continue.
```

---

### 3. **The Checkpoint System**

In `TODO.md`, add checkpoints:

```markdown
## 🎯 Feature: User Dashboard

### Checkpoint 1: Data Layer ✅
- [x] Create database schema
- [x] Write data access functions
- [x] Add tests

### Checkpoint 2: API Layer (IN PROGRESS)
- [x] Create endpoints
- [ ] Add validation
- [ ] Add tests

### Checkpoint 3: Frontend (TODO)
- [ ] Build components
- [ ] Connect to API
- [ ] Add loading states
```

Complete one checkpoint fully before moving to the next.

---

## 🚨 Common Pitfalls & Solutions

### Pitfall 1: Context Overload

**Problem:** Too much context, AI gets confused or slow.

**Solution:**

- Keep `CONTEXT.md` under 500 lines
- Archive old lessons to `LESSONS-ARCHIVE.md`
- Split large contexts by feature/module

---

### Pitfall 2: Vague Requests

**Problem:** "Make it better" → AI guesses wildly

**Solution:** Be specific about the metric

- "Reduce API response time by 50%"
- "Add error handling for network failures"
- "Make the button more accessible (WCAG AA compliance)"

---

### Pitfall 3: Not Reviewing Generated Code

**Problem:** Blindly accepting AI code leads to bugs

**Solution:**

1. Always read the code
2. Test it locally
3. Ask AI to explain anything unclear
4. Use the code reviewer pattern (see above)

---

### Pitfall 4: Lost Progress

**Problem:** Session ends, lose context of what you were doing

**Solution:**

- Update `TODO.md` after every meaningful change
- Use `HANDOFF.md` for session transitions
- Commit frequently with descriptive messages

---

## 🛠️ Tooling Setup

### Recommended File Structure

```
/project-root
├── README.md
├── TODO.md           ← Your living roadmap
├── CONTEXT.md        ← Project brain
├── LESSONS.md        ← Mistakes & wisdom
├── CONVENTIONS.md    ← Code style guide
├── HANDOFF.md        ← Session transitions
├── /context          ← Feature-specific contexts
│   ├── auth-flow.md
│   └── payment-flow.md
├── /prompts          ← Agent personas
│   ├── backend-agent.md
│   ├── frontend-agent.md
│   ├── code-reviewer.md
│   └── documenter.md
├── /docs             ← Generated documentation
└── /src              ← Your actual code
```

---

### Cursor-Specific Tips

1. **Use `.cursorrules` file** to set project-wide AI behavior:

```
You are working on a TypeScript/React project.

Always:
- Use TypeScript strict mode
- Follow conventions in CONVENTIONS.md
- Add JSDoc comments for complex functions
- Write tests alongside implementation

Never:
- Use `any` type
- Ignore TypeScript errors
- Skip error handling
```

2. **Tag files for context:**

```
@CONTEXT.md @TODO.md - What should I work on next?
```

---

### Claude Code-Specific Tips

1. **Start sessions with context:**

```bash
cc chat --context TODO.md --context CONTEXT.md
```

2. **Use file references:**

```
@src/auth/middleware.ts needs refactoring - make it more modular
```

3. **Chain commands:**

```
Please implement the feature, then run tests, then update TODO.md
```

---

## 🎓 The Vibe Coding Mindset

### You Are The Product Manager

- Define WHAT needs to happen
- Clarify WHY it matters
- Set quality standards
- Make judgment calls

### AI Is The Senior Engineer

- Implements HOW
- Suggests technical approaches
- Spots edge cases
- Writes the code

### Together You Are Faster

- You think in outcomes and architecture
- AI handles syntax, boilerplate, patterns
- You review, test, refine
- Iterate 10x faster than solo coding

---

## 📋 Quick Reference Checklist

Before starting a feature:

- [ ] Updated `TODO.md` with clear task
- [ ] Reviewed relevant `LESSONS.md` entries
- [ ] Checked `CONTEXT.md` for architecture notes
- [ ] Created feature context file if needed (for complex features)

During development:

- [ ] Prompts include context, constraints, and desired outcome
- [ ] Requested explanation before implementation (for complex changes)
- [ ] Reviewed generated code before accepting
- [ ] Tests added/updated
- [ ] Documentation updated

After completing:

- [ ] `TODO.md` updated (mark done, add new items)
- [ ] `LESSONS.md` updated if learned something
- [ ] Code committed with clear message
- [ ] `HANDOFF.md` updated if switching contexts

---

## 🚀 Level Up: Advanced Patterns

### Pattern: The Spec-First Approach

Before implementing, create a spec:

**`/specs/user-search-feature.md`**

```markdown
# User Search Feature Spec

## Goal
Allow admins to search for users by name, email, or signup date.

## Requirements
1. Search input in admin dashboard
2. Real-time search (debounced, 300ms)
3. Results show: name, email, signup date, status
4. Pagination (20 results per page)
5. Sort by: name, email, signup date

## API Design
GET /api/admin/users/search?q=john&page=1&sort=name

## UI Mockup
[Screenshot or description]

## Edge Cases
- Empty query → show all users
- No results → show "No users found"
- Special characters in query → sanitize

## Testing Criteria
- [ ] Search returns correct results
- [ ] Pagination works
- [ ] Sorting works
- [ ] No SQL injection vulnerability
```

Then: `@user-search-feature.md - implement the backend API`

---

### Pattern: The Error Catalog

**`ERROR-CATALOG.md`**

```markdown
# Error Catalog

## AUTH-001: Invalid JWT Token
**When:** Token is malformed or expired
**Response:** 401 Unauthorized
**Message:** "Invalid or expired token"
**Action:** User should re-login

## PAYMENT-002: Stripe Webhook Verification Failed
**When:** Webhook signature doesn't match
**Response:** 400 Bad Request
**Message:** "Invalid webhook signature"
**Action:** Log to Sentry, alert team

[Add more as you encounter them]
```

Reference when handling errors: `Use error code AUTH-001 from ERROR-CATALOG.md`

---

## 🎯 Final Thoughts

**Vibe coding is a skill.** You'll get better with practice. The key is:

1. **Structure your knowledge** (CONTEXT, TODO, LESSONS, CONVENTIONS)
2. **Be specific in requests** (context + constraints + outcome)
3. **Review everything** (AI is fast but not infallible)
4. **Compound your learning** (LESSONS.md grows with you)
5. **Iterate quickly** (small steps > big leaps)

**Remember:** You're not replacing thinking with AI. You're **amplifying your thinking** by offloading implementation details.

---

## 📚 Resources

- [Anthropic Prompt Engineering Guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Cursor Documentation](https://cursor.sh/docs)
- [Effective AI Coding Patterns (Blog)](https://example.com/) ← Research your favorites

---

**Happy vibe coding! 🎉**

_Last updated: 2024-02-12_