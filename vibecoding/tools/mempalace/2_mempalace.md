
ref: 
https://mempalaceofficial.com/guide
https://mempalaceofficial.com/concepts/knowledge-graph.html

---

Let me look up what "mempalace" specifically is for Claude Code.Got it. Here's a focused breakdown specifically for MemPalace:

---

## MemPalace + Claude Code — How It Works

### The Core Idea

MemPalace organizes AI memory like the ancient Greek method of loci — your conversations are organized into **wings** (people and projects), **halls** (types of memory), and **rooms** (specific ideas). No AI decides what matters — you keep every word, and the structure gives you a navigable map instead of a flat search index.

### Does It Auto-Init? YES and NO

**You need a one-time init:**

```bash
mempalace init ~/projects/myapp   # creates wings for that project
mempalace mine ~/chats/ --mode convos  # backfills past conversations
mempalace mine ~/projects/myapp        # mines project files
```

`init` auto-detects people & projects and creates wings. After that, two Claude Code hooks save periodically and before context compression automatically.

**After init — it runs itself:** For per-message recall on top of file-level chunks, run `mempalace sweep <transcript-dir>` periodically — it stores one verbatim drawer per user/assistant message, idempotent and resume-safe.

---

### Project Memory vs. Conversation (Person) Memory

Both are separate **wings** in the palace:

|Memory Type|Wing|How Populated|
|---|---|---|
|Project context|One wing per project|`mempalace init` + `mine --mode project`|
|Conversations / person|One wing per person|`mine --mode convos` + auto-save hooks|

Each specialist agent gets its own wing and diary in the palace — discoverable at runtime via `mempalace_list_agents`, no bloat in your system prompt.

---

### The CLAUDE.md Requirement

This is the part most people miss. You need a `CLAUDE.md` in your working directory that tells Claude to **proactively use** the memory tools — call `mempalace_status` on wake-up, use `mempalace_add_drawer` and `mempalace_kg_add` when told to remember things. Without this instruction, Claude won't reach for the tools automatically.

---

### TL;DR on Init

- **First time:** you run `init` + `mine` manually — one-time setup
- **Ongoing:** hooks + sweep handle it automatically
- **Project memory & conversation memory** are both supported, each in their own wing
- **Without a `CLAUDE.md` instruction**, Claude won't use memory proactively even if MemPalace is installed


---

```
plugin install + init + mine = fully working, automatic ✅
hooks = optional safety net for long sessions only
retention guide = for people who skipped steps or installed late
```