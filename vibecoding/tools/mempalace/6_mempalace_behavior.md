
Here's the accurate picture:

**What's automatic (via hooks):**

Two hooks for Claude Code and Codex automatically save memories during work. No manual "save" commands needed. The AI does the actual filing — it knows the conversation context, so it classifies memories into the right wings/halls/closets. The hooks just tell it **when** to save. [Mempalaceofficial](https://mempalaceofficial.com/guide/hooks.html)

|Hook|Trigger|What happens|
|---|---|---|
|**Save Hook**|Every 15 human messages|Blocks AI, tells it to save key topics/decisions to palace|
|**PreCompact Hook**|Before context compaction|Emergency save before losing context|

So the **hooks trigger the save** — Claude then decides what to file and where. No `CLAUDE.md` needed for this basic auto-save.

---

**What's NOT automatic:**

The **diary specifically** (`mempalace_diary_write`) — that's a separate, more intentional tool. The auto-save hooks file into **drawers/knowledge graph**, not the diary. Diary is for named agent streams and does need explicit instruction.

---

**So the correct split is:**

|Feature|Automatic?|How|
|---|---|---|
|Saving memories/decisions|✅ Yes|Stop + PreCompact hooks (every 15 msgs)|
|Filing into wings/rooms|✅ Yes|Claude classifies automatically|
|Diary entries|❌ No|Needs explicit instruction in `CLAUDE.md`|
|Session start recall|❌ No|Claude calls `mempalace_status` via MCP|

Sorry for the earlier confusion — the auto-save is real, it just works through hooks rather than diary.