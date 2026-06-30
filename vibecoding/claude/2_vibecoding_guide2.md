# Vibe Coding: AI-Assisted Development Guide

A practical guide for effective collaboration with AI coding assistants (Claude Code, Cursor, GitHub Copilot, etc.)

---

## What is Vibe Coding?

**Vibe coding** is a development approach where you leverage AI assistants to handle implementation while you focus on architecture, requirements, and quality control. It's not about writing less code—it's about **thinking more and typing less**.

---

## Core Principles

### 1. Context is King

AI needs context to be effective. The more relevant information you provide, the better the results.

### 2. Iterate, Don't Generate

Build features incrementally rather than asking for complete implementations in one shot.

### 3. You Review Everything

AI is a tool, not a replacement for judgment. Always review, test, and understand the code.

### 4. Document as You Go

Maintain living documentation that both you and AI can reference.

### 5. Learn from Mistakes

Track what works and what doesn't to improve your prompting over time.

---

## Essential Persistent Notes System

Maintain these files in your project root. They serve as both human reference and AI context.

### `README.md` - Project Overview

```markdown
# Project Name

## What This Does
Brief description of the application/library

## Tech Stack
- Language/Framework
- Database
- Key libraries
- Deployment platform

## Getting Started
Installation and setup instructions

## Project Structure
Overview of directory organization
```

---

### `CONTEXT.md` - Current State & Architecture

This is your project's memory. Update it as decisions are made.

```markdown
# Project Context

## Architecture Overview
High-level system design, data flow, key components

## Technology Choices
- Why we chose X over Y
- Key dependencies and their purposes
- Deployment strategy

## Important Decisions
Date-stamped log of architectural choices and reasoning

## Current Focus
What's being worked on right now

## Known Constraints
- Performance requirements
- Browser/platform support
- Third-party API limitations
- Budget/resource constraints
```

**Update frequency:** After major architectural decisions or technology changes

---

### `TODO.md` - Task Tracking

Clear, prioritized list of what needs to be done.

```markdown
# TODO

## Now (Current Sprint/Week)
- [ ] Task description with enough detail
- [ ] Another specific task
- [x] Completed tasks stay for context

## Next
- [ ] Upcoming priorities
- [ ] Feature ideas ready to implement

## Backlog
- [ ] Future enhancements
- [ ] Technical debt items
- [ ] Nice-to-have features

## Blocked
- [ ] Task waiting on external dependency
  Reason: Waiting for API access from vendor
```

**Update frequency:** Daily or at start/end of each coding session

---

### `CONVENTIONS.md` - Code Standards

Define your coding style so AI matches it consistently.

```markdown
# Code Conventions

## Naming
- Files: snake_case / PascalCase / kebab-case (pick one)
- Variables: camelCase
- Constants: UPPER_SNAKE_CASE
- Classes: PascalCase

## Code Organization
- File structure preferences
- Module/component organization
- Import ordering

## Patterns to Follow
- Error handling approach
- Logging strategy
- Comment style
- Testing structure

## Patterns to Avoid
- Specific anti-patterns for your stack
- Deprecated approaches
- Common pitfalls

## Dependencies
- How to evaluate new dependencies
- Preferred libraries for common tasks
```

**Update frequency:** When establishing new patterns or discovering better approaches

---

### `CHANGELOG.md` - What Changed and Why

Track significant changes, not every commit.

```markdown
# Changelog

## [Unreleased]
### Added
### Changed
### Fixed

## [1.2.0] - 2024-02-12
### Added
- User authentication with JWT
- Email verification flow

### Changed
- Migrated from REST to GraphQL for main API
- Reason: Reduced over-fetching, better type safety

### Fixed
- Race condition in payment processing
```

**Update frequency:** When completing features or fixing significant bugs

---

### `LESSONS.md` - Learning Log

Capture mistakes and insights to avoid repeating them.

```markdown
# Lessons Learned

## 2024-02-12: AI Generated Code Review

### What Happened
Asked AI to "refactor the entire auth system" in one prompt. Got 500 lines of code that broke existing functionality.

### What Went Wrong
- Too broad a scope
- Didn't specify constraints
- No incremental testing

### What to Do Instead
- Break refactoring into small, testable chunks
- Specify: "Don't modify existing API contracts"
- Review each change before proceeding

### Prompt That Worked
"Refactor the auth middleware to use async/await. Keep the same function signature and behavior. Explain changes before implementing."

---

## 2024-02-10: Dependency Hell

### What Happened
Added a library that conflicted with existing dependencies, broke the build.

### Lesson
Always check compatibility before adding dependencies. Ask AI: "Will this library conflict with [existing stack]?"

### Prevention
Added dependency review checklist to CONVENTIONS.md
```

**Update frequency:** Whenever you learn something worth remembering

---

## Effective Prompting Strategies

### The Anatomy of a Good Prompt

```
[CONTEXT] What AI needs to know about the current state
[TASK] What you want done
[CONSTRAINTS] What must/must not happen
[FORMAT] How you want the output
```

### Examples

❌ **Vague:** "Add authentication"

✅ **Specific:**

```
Context: Express API using TypeScript, PostgreSQL database
Task: Implement JWT-based authentication
Constraints:
- Use existing User model (has email, password fields)
- Don't modify existing routes
- Include refresh token mechanism
Format:
- Middleware for validating tokens
- Login/logout endpoints
- Error handling
Refer to CONVENTIONS.md for error handling pattern
```

---

❌ **Too Broad:** "Build the user dashboard"

✅ **Incremental:**

```
Step 1: "Create React component skeleton for user dashboard with sections: profile, recent activity, settings. Just layout, no data yet."

Step 2: "Add data fetching for user profile using existing API endpoint /api/user/profile"

Step 3: "Add recent activity list, fetching from /api/user/activity"
```

---

### Prompt Patterns That Work

#### 1. **The Explainer Pattern**

```
Before implementing, explain:
1. Your approach
2. What files will change
3. Potential side effects
Then implement if I approve.
```

#### 2. **The Constraint Pattern**

```
Implement [feature] with these constraints:
- MUST: maintain backward compatibility
- MUST: follow error handling pattern in CONVENTIONS.md
- MUST NOT: modify the database schema
- MUST NOT: add new dependencies
```

#### 3. **The Context Reference Pattern**

```
@CONTEXT.md @CONVENTIONS.md
Implement user registration endpoint
```

#### 4. **The Review Pattern**

```
Review this code for:
- Security vulnerabilities
- Performance issues
- Code style violations (see CONVENTIONS.md)
- Missing error handling
```

#### 5. **The Test-First Pattern**

```
Write tests for a function that [does X]
Then implement the function to pass those tests
```

---

## Session Workflow

### Starting a Session

1. **Review project state**
    
    - Read TODO.md to see what's pending
    - Check CONTEXT.md for recent changes
    - Review LESSONS.md for relevant past issues
2. **Set session goal**
    
    - Pick 1-3 related tasks from TODO.md
    - Estimate scope (can this be done in one session?)
    - Note any dependencies or blockers
3. **Gather context**
    
    - Identify which files will be involved
    - Note any constraints or requirements
    - Check CONVENTIONS.md for relevant patterns

### During Development

1. **Break work into chunks**
    
    - Each prompt should have a clear, testable outcome
    - Aim for 10-50 lines of code per iteration
    - Review each change before moving forward
2. **Verify as you go**
    
    - Test after each change
    - Read the code, don't just accept it
    - Ask "what does this do?" if unclear
3. **Update notes in real-time**
    
    - Mark completed tasks in TODO.md
    - Add learnings to LESSONS.md
    - Update CONTEXT.md if architecture changes

### Ending a Session

1. **Commit & document**
    
    - Commit working code with clear messages
    - Update CHANGELOG.md for significant changes
    - Update TODO.md with new tasks discovered
2. **Leave breadcrumbs**
    
    - Note where you left off in TODO.md
    - Document any partial work or known issues
    - Set clear next steps for future you (or others)

---

## Common Pitfalls & Solutions

### Pitfall: "AI doesn't understand my project"

**Solution:** Improve CONTEXT.md. Include architecture diagrams, key decisions, and current state.

### Pitfall: "Generated code doesn't match our style"

**Solution:** Maintain detailed CONVENTIONS.md. Reference it in prompts: `Follow CONVENTIONS.md`

### Pitfall: "AI keeps making the same mistakes"

**Solution:** Document the issue in LESSONS.md. Reference it when relevant: `Avoid the issue described in LESSONS.md dated 2024-02-10`

### Pitfall: "I don't know what to ask next"

**Solution:** Review TODO.md. Break large tasks into smaller, concrete steps.

### Pitfall: "Code works but I don't understand it"

**Solution:** Ask AI to explain: `Explain this code line by line, including why each part is necessary`

### Pitfall: "Too much context, AI gets confused"

**Solution:** Be selective. Only include relevant files/sections. Use specific line references: `See lines 45-67 in auth.ts`

---

## Skills: Specialized Prompting Techniques

Think of "skills" as reusable prompt templates for specific tasks.

### Skill Example: Code Review

Create a file: `/prompts/code-review.md`

```markdown
# Code Review Skill

When reviewing code, check for:

1. **Correctness**
   - Does it solve the stated problem?
   - Are there edge cases not handled?

2. **Security**
   - Input validation
   - Authentication/authorization
   - Data exposure risks

3. **Performance**
   - Inefficient algorithms
   - Unnecessary database queries
   - Memory leaks

4. **Maintainability**
   - Clear naming
   - Adequate comments
   - Proper error handling
   - Test coverage

5. **Style**
   - Follows CONVENTIONS.md
   - Consistent with existing code

Format response as:
✅ Strengths
⚠️ Suggestions  
❌ Critical issues
```

**Usage:** `@code-review.md Review src/auth/middleware.ts`

---

### Skill Example: API Design

Create: `/prompts/api-design.md`

```markdown
# API Design Skill

When designing APIs, follow:

1. **RESTful Conventions**
   - Use HTTP verbs correctly (GET, POST, PUT, DELETE)
   - Plural nouns for resources
   - Nested routes for relationships

2. **Response Format**
   ```json
   {
     "data": {},
     "error": null,
     "meta": {}
   }
```

3. **Status Codes**
    
    - 200: Success
    - 201: Created
    - 400: Bad request
    - 401: Unauthorized
    - 404: Not found
    - 500: Server error
4. **Versioning**
    
    - Include version in URL: `/api/v1/`
5. **Documentation**
    
    - Request/response examples
    - Required vs optional fields
    - Error cases

````

**Usage:** `@api-design.md Design an endpoint for user profile updates`

---

### Skill Example: Test Writing

Create: `/prompts/test-writer.md`
```markdown
# Test Writing Skill

Write tests that cover:

1. **Happy Path**
   - Normal, expected usage
   - Typical input → expected output

2. **Edge Cases**
   - Empty input
   - Maximum values
   - Minimum values
   - Boundary conditions

3. **Error Cases**
   - Invalid input
   - Missing required fields
   - Permission issues
   - External failures (network, database)

4. **Test Structure**
````

describe('Feature/Component') test('should do X when Y') // Arrange // Act // Assert

```

5. **Naming**
- Clear, descriptive test names
- "should [expected behavior] when [condition]"
```

**Usage:** `@test-writer.md Write tests for the authentication middleware`

---

## Rules for Effective AI Collaboration

### Rule 1: Start Small, Scale Up

Begin with a minimal working version, then enhance incrementally.

### Rule 2: One Change at a Time

Don't mix refactoring with feature additions. Separate concerns.

### Rule 3: Always Test

Never accept AI-generated code without testing it.

### Rule 4: Understand Before Accepting

If you don't understand the code, ask for explanation. Don't merge what you don't grasp.

### Rule 5: Specify the Non-Negotiables

Be explicit about what must not change (API contracts, database schemas, etc.)

### Rule 6: Use Version Control Religiously

Commit working code frequently. Makes it easy to revert bad AI suggestions.

### Rule 7: Document Decisions

Future you (and future AI prompts) will thank you for context.

### Rule 8: Review with Fresh Eyes

Take breaks. Review AI code when you're not rushed.

### Rule 9: Maintain Your Standards

Don't let AI lower your code quality bar. Enforce your conventions.

### Rule 10: Learn from Each Session

Update LESSONS.md with what works and what doesn't.

---

## Advanced Patterns

### Pattern: Feature Specification Files

For complex features, create a spec first:

`/specs/user-search.md`

```markdown
# User Search Feature

## Objective
Allow admins to search users by name, email, or account status

## Requirements
- [ ] Search input with autocomplete
- [ ] Filter by: active/inactive status, signup date range
- [ ] Sort by: name, email, signup date
- [ ] Pagination: 20 results per page
- [ ] Export results to CSV

## API Endpoints
GET /api/admin/users/search
  Query params: q, status, dateFrom, dateTo, page, sort

## UI Components
- SearchBar
- FilterPanel
- ResultsTable
- Pagination

## Test Cases
- Empty query returns all users
- Special characters are escaped
- No SQL injection vulnerability
- Export works for large datasets
```

Then: `@user-search.md Implement the backend API endpoint`

---

### Pattern: Architecture Decision Records (ADRs)

Document major decisions:

`/docs/adr/001-choose-database.md`

```markdown
# ADR 001: Choose PostgreSQL over MongoDB

## Status
Accepted

## Context
Need to choose database for user data, relationships, transactions

## Decision
Use PostgreSQL

## Rationale
- Strong relational model needed (users, teams, permissions)
- ACID compliance required for billing
- Better tooling for migrations
- Team has PostgreSQL experience

## Consequences
- More complex schema changes vs schemaless
- Need to learn Postgres-specific features
- Hosting slightly more expensive

## Alternatives Considered
- MongoDB: Rejected due to lack of strong relationships
- MySQL: Close second, chose Postgres for better JSON support
```

Reference in prompts: `See ADR-001. Design schema for teams feature following same principles.`

---

### Pattern: Error Handling Registry

`/docs/errors.md`

```markdown
# Error Codes

## AUTH-001: Invalid Credentials
**Trigger:** Login with wrong email/password
**Response:** 401
**Message:** "Invalid email or password"
**Client Action:** Show error, allow retry

## AUTH-002: Token Expired
**Trigger:** Request with expired JWT
**Response:** 401
**Message:** "Session expired, please login again"
**Client Action:** Redirect to login

## DB-001: Connection Failed
**Trigger:** Cannot connect to database
**Response:** 503
**Message:** "Service temporarily unavailable"
**Client Action:** Show maintenance page

[Continue for all error types...]
```

**Usage:** `Add error handling using codes from docs/errors.md`

---

## Tool-Specific Tips

### Cursor

- Use `.cursorrules` file to set project-wide AI behavior
- Use `Cmd+K` for inline edits
- Use `Cmd+L` for chat with full context
- Reference files with `@filename`

### Claude Code

- Start with context: `cc chat --context CONTEXT.md`
- Chain commands: `implement feature && run tests && update docs`
- Use `@` to reference files
- Request explanations: `explain this code change`

### GitHub Copilot

- Write descriptive comments before function implementations
- Use clear function names
- Leverage test-driven development (write test, let Copilot implement)

---

## Measuring Success

You're doing vibe coding well when:

✅ You can explain every line of AI-generated code ✅ Your prompts are getting more specific over time ✅ You catch issues before committing, not after ✅ Your LESSONS.md is growing but mistakes aren't repeating ✅ You're shipping faster without sacrificing quality ✅ Your persistent notes are actually being used (by you and AI) ✅ You can hand off the project and others understand it

You need to improve when:

❌ You're accepting code you don't understand ❌ The same bugs keep appearing ❌ Your prompts are still vague ("make it better") ❌ You're not maintaining your persistent notes ❌ Tests are failing more often ❌ You can't explain architectural decisions ❌ Onboarding new developers is difficult

---

## Quick Reference Checklist

### Before Each Session

- [ ] Review TODO.md
- [ ] Check CONTEXT.md for current state
- [ ] Read relevant LESSONS.md entries
- [ ] Set clear session goal

### During Development

- [ ] Provide specific, contextual prompts
- [ ] Review all generated code
- [ ] Test each change
- [ ] Update TODO.md as you complete tasks
- [ ] Document new learnings

### After Each Session

- [ ] Commit working code
- [ ] Update CHANGELOG.md for significant changes
- [ ] Update TODO.md with next steps
- [ ] Add to LESSONS.md if learned something important
- [ ] Update CONTEXT.md if architecture changed

---

## Conclusion

Vibe coding is not about letting AI write code for you—it's about **strategically collaborating with AI** to build better software faster.

Your job: **Think clearly, specify precisely, review critically** AI's job: **Generate quickly, suggest patterns, handle boilerplate**

The persistent notes (CONTEXT, TODO, LESSONS, CONVENTIONS) are not bureaucracy—they're your **project's knowledge base** that makes both you and AI more effective over time.

Start simple: Create CONTEXT.md and TODO.md today. Build from there.

---

**Version:** 1.0  
**Last Updated:** 2024-02-12