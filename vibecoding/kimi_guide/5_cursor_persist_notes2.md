
 I'll give you the **complete file structure** and **exact rules** to make this work passively (you inform, Cursor jots down).

---

## 📁 Complete File Structure

```
.ai/
├── memory/
│   ├── sessions/                          # Feature-specific (temporary)
│   │   └── 2024-01-20_oauth-google/
│   │       ├── TODO.md                    # Task tracker
│   │       ├── NOTES.md                   # Decisions, errors, discoveries
│   │       ├── CONTEXT.md                 # Code references
│   │       └── FEATURE.md                 # ← Your request: complete feature doc
│   │
│   └── global/                            # Permanent knowledge
│       ├── LESSONS.md                     # Reusable insights
│       └── PATTERNS.md                    # Architecture templates
│
└── skills/
    ├── research-agent.md
    ├── code-agent.md
    ├── review-agent.md
    └── improve-workflow.md
```

---

## 📄 File Purposes (What Goes Where)

| File | Purpose | Lifetime | Example Content |
|------|---------|----------|-----------------|
| **TODO.md** | What to do now | Session only | `- [x] Setup OAuth library` |
| **NOTES.md** | Decisions, errors, learnings | Session only | `10:15 - [Error] State mismatch fixed by...` |
| **CONTEXT.md** | Code map, references | Session only | `Auth handler: src/oauth.ts:45-80` |
| **FEATURE.md** | Complete feature story | Archive after done | What, why, how, architecture, gotchas |
| **LESSONS.md** | Cross-project insights | Permanent | `OAuth: Always validate state param` |
| **PATTERNS.md** | Reusable architectures | Permanent | `Micro-auth service pattern` |

---

## 🎯 FEATURE.md (Your Request)

This is the **master document** for each feature:

```markdown
// .ai/memory/sessions/YYYY-MM-DD_feature-name/FEATURE.md

# Feature: Google OAuth Login

## What
Add Google OAuth2 authentication so users can login with Google accounts

## Why
- Reduce friction vs email/password
- 60% users prefer social login
- Remove password reset support burden

## How (Architecture)
```
[User clicks Login] 
  → [Frontend] /auth/google
  → [Backend] generate state, redirect to Google
  → [Google] consent screen
  → [Callback] /auth/google/callback
  → [Verify] state + code
  → [Create/Update] User record
  → [Issue] JWT tokens
  → [Redirect] to dashboard
```

## Implementation Flow
1. ✅ Setup passport-google-oauth20
2. ✅ Add Google dev credentials
3. ✅ Implement /auth/google endpoint
4. ✅ Implement callback handler
5. ⏳ Add user creation logic ← CURRENT
6. ⏳ JWT token generation
7. ⏳ Frontend login button

## Key Decisions
- **Library**: passport-google-oauth20 (vs manual) - faster, tested
- **State storage**: Redis 5min TTL (vs session) - stateless servers
- **User matching**: googleId field (vs email) - email can change

## Gotchas & Solutions
| Problem | Solution |
|---------|----------|
| State mismatch errors | Validate before code exchange, clear error message |
| Existing email users | Prompt to link accounts, don't auto-merge |

## Code References
- Entry: `src/routes/auth.ts:15-45`
- Strategy: `src/services/google-oauth.ts`
- User model: `src/models/User.ts` (added googleId field)

## Testing Checklist
- [ ] Happy path: new user
- [ ] Happy path: existing user link
- [ ] Error: denied consent
- [ ] Error: invalid state
- [ ] Error: Google API down

## Related
- Similar to: `../2024-01-10_facebook-oauth/FEATURE.md`
- Depends on: JWT middleware (already exists)
```

---

## ⚙️ Passive Rules (You Inform, Cursor Jots)

Add to `.cursorrules`:

```markdown
## Memory System (PASSIVE - You trigger, Cursor executes)

### When You Say → Cursor Does

| You Say | Cursor Action |
|---------|---------------|
| **"Start feature [name]"** | Create session folder, init TODO.md + FEATURE.md with template |
| **"Note: [thing]"** or **"Remember: [thing]"** | Append to NOTES.md with timestamp |
| **"Decided: [choice]"** | Add to FEATURE.md ## Key Decisions + NOTES.md |
| **"Context: [code location]"** | Add to CONTEXT.md |
| **"Update feature doc"** | Sync FEATURE.md with current implementation state |
| **"Checkpoint"** | Summarize progress to NOTES.md, update TODO.md checkboxes |
| **"Stuck: [problem]"** | Log blocker to NOTES.md, suggest solutions |
| **"Fixed: [solution]"** | Append resolution to NOTES.md, mark blocker resolved |
| **"Done"** or **"Complete"** | Finalize FEATURE.md, extract lessons to LESSONS.md, archive session |
| **"Pattern: [name]"** | Add to PATTERNS.md for reuse |

### Auto-Behaviors (Always On)

- After writing code → Suggest: "Shall I update CONTEXT.md with new files?"
- After error+fix → Auto-append to NOTES.md: `## HH:MM - [Fix] [description]`
- Before mode switch → Auto: "Checkpointing progress..."
- End of session → Remind: "Say 'Done' to compact lessons"

### File Formats (Strict)

**NOTES.md:**
```markdown
## HH:MM - [Category] Description
Categories: [Discovery], [Error], [Fix], [Decision], [Blocker], [Refactor]
```

**CONTEXT.md:**
```markdown
## Component Name
- File: `path/to/file.ext:start-end`
- Purpose: One-line what it does
- Depends on: [other components]
```

**LESSONS.md extract:**
```markdown
- [DATE] [Feature-type]: [Insight]
  Context: [link to FEATURE.md]
  Reuse when: [when to apply]
```
```

---

## 🎮 Your Workflow (Examples)

### Starting
```
You: "Start feature google-oauth"
Cursor: Creates folder, TODO.md, FEATURE.md with template
        "Fill in ## What and ## Why, then I'll help with ## How"
```

### Working
```
You: "Note: passport library needs state session"
Cursor: Appends to NOTES.md: `## 10:15 - [Discovery] passport library needs state session`

You: "Decided: use Redis for state storage"
Cursor: Adds to FEATURE.md ## Key Decisions
        Appends to NOTES.md: `## 10:30 - [Decision] Redis for state storage (TTL 5min)`

You: "Context: auth handler is src/oauth.ts:45-80"
Cursor: Adds to CONTEXT.md
```

### Progress
```
You: "Checkpoint"
Cursor: Updates TODO.md checkboxes
        Summarizes to NOTES.md: `## 11:00 - [Progress] Completed OAuth setup, starting user logic`
```

### Problem
```
You: "Stuck: state parameter not persisting"
Cursor: Logs to NOTES.md: `## 11:15 - [Blocker] State parameter not persisting`
        Suggests: "Check Redis connection? Or use encrypted cookie instead?"

You: "Fixed: needed to set sameSite: none for cross-domain"
Cursor: Appends: `## 11:25 - [Fix] State persistence: set sameSite: none for cross-domain`
        Updates FEATURE.md ## Gotchas & Solutions
```

### Done
```
You: "Done"
Cursor: Finalizes FEATURE.md (marks complete, fills testing results)
        Extracts to LESSONS.md: `- [2024-01-20] OAuth: Always check sameSite cookie settings for cross-domain`
        "Session archived. Lessons extracted. Delete folder or keep for reference?"
```

---

## 🎯 Skills vs Orchestrator (Final Answer)

**Minimal orchestrator + specific skills = Best**

```markdown
// .cursorrules (orchestrator - 10 lines max)
Route to skills: /research, /code, /review, /improve
Memory triggers: Start, Note, Decided, Context, Checkpoint, Stuck, Fixed, Done
Auto: Update TODO after tasks, suggest CONTEXT updates, remind to Done
```

Then use skills explicitly:
```
/research find existing auth patterns
/code implement Google OAuth strategy  
/review check security before commit
/improve suggest workflow optimizations
```

---

## Summary Table

| You Say | File Updated | Content |
|---------|--------------|---------|
| "Start feature X" | TODO.md, FEATURE.md | Template initialized |
| "Note/Remember" | NOTES.md | Timestamped observation |
| "Decided" | FEATURE.md + NOTES.md | Decision with rationale |
| "Context" | CONTEXT.md | Code location reference |
| "Checkpoint" | TODO.md + NOTES.md | Progress summary |
| "Stuck/Fixed" | NOTES.md + FEATURE.md | Problem + solution |
| "Done" | LESSONS.md | Extracted reusable knowledge |

**Passive**: Cursor suggests updates, you just say the trigger word.
**Active**: Cursor auto-updates TODO/NOTES based on actions.