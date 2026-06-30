
 I understand the confusion. Let me simplify this completely.

---

## The Simple Truth

**You have 2 options. Pick one:**

### Option A: You Drive (Recommended)
- You create files manually or say "create todo"
- You decide what goes where
- Cursor just writes what you tell it

### Option B: Cursor Drives (Complex)
- Cursor decides when to update what
- Requires heavy rules
- Easy to mess up

**I recommend Option A. Here's why:**

---

## The Only 3 Files You Need

| File | Purpose | When You Update | Example |
|------|---------|-----------------|---------|
| **TODO.md** | What to do | Start of task, when progress made | `- [x] Setup OAuth` |
| **NOTES.md** | What you learned | When you hit problem/solution | `State mismatch: fixed by adding cookie` |
| **FEATURE.md** | Complete story | At end, you write or cursor summarizes | Full implementation doc |

**No CONTEXT.md. No global folder. No auto-updates.**

---

## Your Actual Workflow

### 1. Start Feature
```
You: "Create todo for Google OAuth"
Cursor: Creates TODO.md with your tasks

You: [work work work]
```

### 2. During Work
```
You: "Add to notes: state parameter must be validated"
Cursor: Appends to NOTES.md

You: [fix bug]
You: "Add to notes: sameSite=none fixes cross-domain issue"
Cursor: Appends to NOTES.md
```

### 3. End Feature
```
You: "Create feature doc summarizing implementation"
Cursor: Reads TODO.md + NOTES.md → Writes FEATURE.md

Or:

You: Write FEATURE.md yourself using NOTES as reference
```

---

## When to Update What (Simple Rules)

| Moment | You Say | File |
|--------|---------|------|
| Starting | "Create todo" | TODO.md |
| Made progress | "Update todo, mark X done" | TODO.md |
| Learned something | "Add note: [thing]" | NOTES.md |
| Found bug fix | "Add note: fixed X by doing Y" | NOTES.md |
| Feature done | "Summarize into feature doc" | FEATURE.md |

**That's it. No auto-updates. No complex rules.**

---

## Minimal .cursorrules

```markdown
When I say:
- "Create todo for [feature]" → Create TODO.md with template
- "Add note: [text]" → Append to NOTES.md with timestamp
- "Update todo" → Ask what to check off
- "Summarize feature" → Read TODO + NOTES → Create FEATURE.md

Template for TODO.md:
# [Feature Name]
## Tasks
- [ ] Task 1
- [ ] Task 2

Template for NOTES.md:
# Notes
## YYYY-MM-DD HH:MM
[content]

Template for FEATURE.md:
# Feature: [Name]
## What
## How
## Decisions
## Gotchas
## Code Locations
```

---

## Example Session

```
You: "Create todo for OAuth"

Cursor: [creates TODO.md]
# OAuth Implementation
## Tasks
- [ ] Setup Google app
- [ ] Install passport
- [ ] Implement login route
- [ ] Handle callback

You: [do work, install passport]

You: "Update todo, mark setup and install done"

Cursor: [updates TODO.md]
- [x] Setup Google app
- [x] Install passport
- [ ] Implement login route ← current

You: [implement route, hit error with state parameter]

You: "Add note: state parameter must be validated or Google rejects"

Cursor: [appends to NOTES.md]
## 2024-01-20 10:15
State parameter must be validated or Google rejects

You: [fix it, continue]

You: "Add note: used Redis to store state with 5min TTL"

Cursor: [appends to NOTES.md]

You: [finish feature]

You: "Summarize into feature doc"

Cursor: [reads TODO.md + NOTES.md → creates FEATURE.md]
# Feature: OAuth Implementation
## What
Google OAuth login for users

## How
Used passport-google-oauth20, Redis for state storage

## Decisions
- Redis over session (stateless servers)
- 5min TTL on state (security)

## Gotchas
- State parameter must be validated
- Cross-domain needs sameSite=none

## Code Locations
- Route: src/auth.ts:10-30
- Handler: src/oauth.ts:45-80
```

---

## Answer to Your Question

> "Do I need to tell cursor to create todo"

**Yes.** Say "Create todo" or make the file yourself.

> "When to update which file"

| File | Trigger |
|------|---------|
| TODO | When you start, when you finish a task |
| NOTES | When you learn something worth remembering |
| FEATURE | At end, to summarize everything |

> "Feature note where it goes"

Same folder as TODO and NOTES:
```
oauth-feature/
├── TODO.md      (tasks)
├── NOTES.md     (learnings)
└── FEATURE.md   (final summary)
```

Or just **one file FEATURE.md** that you update throughout:
```
# OAuth Feature

## Todo
- [x] Setup
- [ ] Implement

## Notes
- State param required
- Use Redis

## Implementation
[final code explanation]
```

**Simplest: One FEATURE.md, you update it as you go.**