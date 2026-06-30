
That's a solid instinct — you're basically creating a **handoff document** that any agent (or future you) can cold-start from.

Here's what to ask in your current chat:

---

**Prompt to give it:**

> "Create a `progress.md` file summarizing everything we've done in this conversation. Include:
> 
> - **Goal** — what we're building and why
> - **Approach** — how we're tackling it (one subtask at a time, patterns we agreed on, conventions followed)
> - **Progress** — subtasks completed, what was done in each, key decisions made
> - **Learnings** — patterns that worked, things to avoid, any gotchas discovered
> - **Pending** — remaining subtasks with enough context for a new agent to pick up
> - **How to continue** — a short note on how the next agent should approach the remaining work
> 
> Write it so a completely fresh Claude with zero context can read it and continue exactly where we left off."

---

The last line is the key instruction — **"fresh Claude with zero context"** forces it to be self-contained rather than assuming shared knowledge.

And as subtasks get done in future chats, just ask Claude to **update the same file** before closing the conversation. That way `progress.md` stays the single source of truth across all sessions. Think of it like a living captain's log.

---
 
## In New Chat

```
@docs/progress.md 
I am doing revamp of key-insights analytics panel. please check the progress for entire context. once done let me know ie ack it just then we will resume ahead !!
```