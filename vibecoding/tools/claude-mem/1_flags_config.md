
Got it — it's documented. Found it in the Advanced Settings section.

**`CLAUDE_MEM_CONTEXT_SHOW_LAST_SUMMARY: false`** means:

> Do **not** inject the previous session's **AI-generated summary** into the new session's context at `SessionStart`.

The docs confirm two similar flags:

|Setting|Default|What it injects|
|---|---|---|
|`CLAUDE_MEM_CONTEXT_SHOW_LAST_SUMMARY`|`false`|Previous session's compressed narrative summary|
|`CLAUDE_MEM_CONTEXT_SHOW_LAST_MESSAGE`|`false`|Previous session's final message|

Both are **off by default** — so the default injection is only the observations table, not the summary or last message.

---

**When would you turn it on?**

Set `CLAUDE_MEM_CONTEXT_SHOW_LAST_SUMMARY: true` if you want Claude to start each session with a **paragraph-level recap** of what happened last session — useful for long-running projects where you want continuity of narrative, not just a list of observations.

**Why keep it false?** The summary is an additional token cost on top of the 50 observations already injected. Since you have ECC already handling session summaries, keeping this `false` avoids double-injecting the same kind of content.