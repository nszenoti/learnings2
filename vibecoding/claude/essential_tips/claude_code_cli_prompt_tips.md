
Since you’re working in a CLI, you want a template that is "dense" but organized. You don't want to type a novel every time, but you want to ensure Claude doesn't go rogue on your codebase.

Here is a high-impact, **"CLI-Friendly" Template** you can keep in a notes app or a `prompts.md` file in your repo. You can just fill it out and paste it into the terminal.

---

### The "CLI-Power" Template

Plaintext

```
[CONTEXT]: (e.g., Working on the /api/v2 routes. Refactoring the login logic.)
[GOAL]: (e.g., Replace JWT with OAuth2.)
[CONSTRAINTS]: (e.g., No new dependencies. Keep existing unit tests passing. Use TypeScript interfaces.)
[REFERENCE]: (e.g., See /utils/auth.ts for the utility functions I want you to use.)
```

### Why this works for a CLI:

- **No "Role" needed:** Since it’s Claude Code, it already knows it's a developer. No need to say "Act as a Senior Engineer."
    
- **Separation of Concerns:** By labeling `[CONSTRAINTS]`, you prevent the AI from making "creative" choices that break your linting or architecture.
    
- **Context Injection:** In a CLI, Claude sometimes "looks" at the wrong files. The `[REFERENCE]` tag tells it exactly where to point its "eyes" first.
    

---

### Real-World Example

If you were to paste this into your terminal:

> **[CONTEXT]:** The `Dashboard.tsx` component is getting too bulky.
> 
> **[GOAL]:** Extract the "User Stats" section into its own component called `UserStatsCard.tsx`.
> 
> **[CONSTRAINTS]:** Use functional components. Don't change the Tailwind classes. Keep the props interface in a separate `types.ts` file.

### Pro-Tip: The "Incremental" Method

Since you are in a CLI environment, you don't always have to provide a massive structured prompt upfront. You can use **Plain Para** for the start and **Structure** for the polish:

1. **Start (Plain):** "Hey Claude, let's look at the Dashboard component. What's the best way to break this up?"
    
2. **Middle (Conversation):** "I agree, let's pull out the stats section."
    
3. **Finish (Structured):** "Okay, do it now. **[CONSTRAINTS]:** Use the naming convention `Component.module.css` for any new styles."
    

---

**Would you like me to create a "System Prompt" version of this that you can actually save as a `.claudecode/config` file (if your version supports it) so it always follows these rules?**