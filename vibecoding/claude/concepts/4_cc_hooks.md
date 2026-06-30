
Claude Code has built-in lifecycle events that fire automatically:

```
You open Claude Code        → SessionStart hook fires
You send any message        → UserPromptSubmit hook fires  
Claude uses a tool          → PostToolUse hook fires
Claude finishes responding  → Stop hook fires
You close Claude Code       → SessionEnd hook fires
```

So the flow for a real working session looks like:

```
Open Claude Code
  → SessionStart: past memory injected once

Message 1, 2, 3... 50...
  → PostToolUse firing silently each time
  → observations accumulating in background
  → zero impact on your context window

Close Claude Code
  → SessionEnd: everything compressed → saved to SQLite
  → ready for next session
```

You never manage any of this. It's entirely automatic.

---

**ECC memory** — learns _how to work better_. It extracts patterns from your sessions and turns them into new skills. Like "every time I hit this type of error, here's the fix pattern." Makes Claude smarter at your workflows over time.

**claude-mem** — remembers _what happened_. Project context, decisions made, bugs fixed, architectural choices. Makes Claude informed about your specific project.

Completely different layers:

```
claude-mem  →  "last week we refactored auth to use JWT"
ECC memory  →  "when debugging JWT issues, follow this pattern"
```

One is episodic memory (what happened), the other is skill memory (how to do things). That's why both together make sense — they don't overlap at all.

---

Exactly, you nailed it.

```
claude-mem
  Session start  → injects past context once
  During session → silent observation only
  Session end    → compresses and saves
  = passive memory layer

ECC memory/skills
  Anytime during session → actively loaded and used
  /learn mid-session     → extract patterns on demand
  continuous-learning    → fires at end, creates new skills
  Next session           → those skills available immediately
  = active workflow layer
```

So claude-mem is purely a **background recorder** during your actual work, while ECC skills are **live participants** in your session that Claude actively draws from while coding.