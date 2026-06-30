
 I'll answer shortly and clearly:

---

## 1. Yes, Different for Each Feature

```
.ai/memory/sessions/
├── 2024-01-15_auth-feature/     ← Feature-specific
│   ├── TODO.md                   (what to do now)
│   ├── NOTES.md                  (decisions, discoveries, errors)
│   └── CONTEXT.md                (code references, links)
│
├── 2024-01-20_payment-bugfix/   ← Different feature
│   ├── TODO.md
│   └── NOTES.md
│
└── global/                       ← Cross-feature (permanent)
    ├── LESSONS.md                (reusable knowledge)
    └── PATTERNS.md               (architectures)
```

---

## 2. How Cursor Knows What to Update

**You don't tell it every time.** Put this in your `.cursorrules`:

```markdown
## Memory Protocol (AUTO-FOLLOW)

On EVERY response:
1. Check TODO.md - update checkboxes if task progressed
2. If you learned something new (error, decision, pattern) → append to NOTES.md
3. If you referenced code → add to CONTEXT.md
4. End of session → extract 1-2 lines to LESSONS.md

Format:
- TODO: `- [x] Done task` or `- [ ] New subtask: ...`
- NOTES: `## HH:MM - [Category] Description`
- CONTEXT: `## Component\n- File: path/to/file.ts (lines X-Y)\n- Purpose: ...`
```

**Cursor follows this automatically** because it's in the rules file loaded every time.

---

## 3. No, You Don't Tell Every Time

**Tell once in `.cursorrules`, then just say:**

```
"Update memory" → Cursor updates all relevant files
"Checkpoint" → Summarize current state to NOTES.md  
"Wrap up" → Compact session to LESSONS.md
```

---

## 4. Generic Template for Feature Memory

```markdown
// .ai/memory/sessions/YYYY-MM-DD_feature-name/TODO.md
# [Feature Name]

## Goal
One-line objective

## Current State
- [x] Done
- [ ] In progress ← CURRENT
- [ ] Blocked: [why]

## Context
- Related code: `src/...`
- Depends on: [other feature/issue]
- Similar to: [past session link]

## Decisions Log
- [TIME] Chose X over Y because Z

## Blockers
- Need: [what's missing]
```

```markdown
// NOTES.md (auto-updated by Cursor)
## 10:15 - [Discovery] Auth flow uses JWT not sessions
## 10:45 - [Error] Google callback fails with state mismatch
## 10:50 - [Fix] Added state validation, works now
## 11:30 - [Decision] Store refresh tokens encrypted
```

```markdown
// CONTEXT.md (code map)
## Auth Flow
- Entry: `src/routes/auth.ts:15-45`
- Handler: `src/services/oauth.ts:80-120`
- DB Model: `src/models/User.ts:30-50`
```

---

## 5. Separate Skills vs Orchestrator?

**Separate skills > One orchestrator**

| Approach | Problem |
|----------|---------|
| One big orchestrator | Too much context, slow, confusing |
| Separate skills | Load only what you need, clear purpose |

**Best:** Minimal `.cursorrules` (just loads the right skill) + specific skills

```markdown
// .cursorrules (minimal)
Use /research-agent for exploration, /code-agent for writing, /review-agent before commit.
Always update TODO.md after tasks.
```

Then invoke explicitly: `/research-agent find auth patterns`

---

## Quick Summary

| File | What | When Updated | By Who |
|------|------|--------------|--------|
| **TODO.md** | Task list | Every progress | Cursor (auto) |
| **NOTES.md** | Decisions, errors, fixes | When learning | Cursor (auto) |
| **CONTEXT.md** | Code references | When exploring | Cursor (auto) |
| **LESSONS.md** | Reusable knowledge | End of session | You say "wrap up" |

**You only say:** "Update memory" or "Checkpoint" or "Done" — Cursor handles files based on rules.