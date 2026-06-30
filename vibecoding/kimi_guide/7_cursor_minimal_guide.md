
 Yes, exactly. Here's the clean setup:

---

## Per Feature: 3 Files

```
feature-name/
├── TODO.md      (what to do)
├── NOTES.md     (what you learned)  
└── FEATURE.md   (final summary)
```

Plus **one global `.cursorrules`** file.

---

## The Only Rules You Need

```markdown
// .cursorrules (global, always loaded)

When I say:
- "Create todo for [feature]" → Create TODO.md with tasks
- "Add note: [text]" → Append to NOTES.md with timestamp  
- "Update todo" → Ask what to check off
- "Summarize feature" → Read TODO+NOTES → Write FEATURE.md

For architecture tasks:
- "Design [system]" → Ask constraints, draw diagram, write ADR

For coding tasks:
- "Implement [feature]" → Check TODO.md first, follow existing patterns

For review tasks:
- "Review this" → Check security, performance, tests
```

---

## Architecture/Code/Review Tasks

**No separate skills needed.** Just tell Cursor what mode:

| Task | You Say | Cursor Does |
|------|---------|-------------|
| **Research** | "Find how auth works in this codebase" | Searches, summarizes to NOTES.md |
| **Architecture** | "Design rate limiter for 10k req/s" | Asks constraints, proposes design, writes to FEATURE.md |
| **Code** | "Implement the login route" | Reads TODO.md, codes, updates progress |
| **Review** | "Review this for security" | Analyzes, lists issues |

**Simple. No /commands. No sub-agents. Just natural language.**

---

## Example Session

```
You: "Create todo for rate limiter"

Cursor: [makes TODO.md]
- [ ] Design algorithm
- [ ] Implement token bucket
- [ ] Add Redis storage
- [ ] Write tests

You: "Design algorithm - token bucket vs sliding window"

Cursor: [explains, you decide]
You: "Add note: chose token bucket for memory efficiency"

You: "Implement token bucket"

Cursor: [codes, asks about Redis connection]
You: "Add note: use existing Redis client from src/redis.ts"

You: "Update todo, mark design and implement done"

You: "Summarize feature"

Cursor: [creates FEATURE.md with design, code, decisions]
```

---

## Bottom Line

- **3 files per feature** (TODO, NOTES, FEATURE)
- **1 global .cursorrules** (simple triggers)
- **No sub-agents** → just say what you want: "design", "implement", "review"
- **You control when** to create/update files