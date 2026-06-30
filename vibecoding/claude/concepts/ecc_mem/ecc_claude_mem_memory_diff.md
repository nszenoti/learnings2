
**ECC's memory tools:**

**`continuous-learning-v2`** — runs as a Stop hook at the end of each session, detects extractable patterns (error resolutions, debugging techniques, project-specific workarounds), and saves them as reusable skills to `~/.claude/skills/learned/`. Essentially it **learns your patterns** and turns them into new skills. [GitHub](https://github.com/affaan-m/ECC/blob/main/skills/continuous-learning/SKILL.md)

**`ck` (Context Keeper)** — persistent per-project memory, auto-loads project context on session start, tracks sessions with git activity. [GitHub](https://github.com/affaan-m/ECC/blob/main/skills/ck/SKILL.md)

**`strategic-compact`** — not really memory, but context management. It monitors context pressure and tells you when to `/compact` so you don't hit the context ceiling mid-task. What persists vs what gets lost on compact is clearly defined. [GitHub](https://github.com/affaan-m/ECC/blob/main/skills/strategic-compact/SKILL.md)

**`/learn` command** — manually triggered mid-session to extract patterns worth saving when you've solved a non-trivial problem. [GitHub](https://github.com/affaan-m/ECC/blob/main/commands/learn.md)

---

**So what's the actual difference vs claude-mem?**

**||ECC memory|claude-mem|
|---|---|---|
|**What it saves**|Patterns → new skills|Everything → compressed observations|
|**Trigger**|End of session / manual `/learn`|Automatic, every tool call|
|**Storage**|Skill files|SQLite + vector search|
|**Purpose**|Make Claude smarter over time|Remember what happened|

ECC teaches Claude **how to work better** from past sessions. claude-mem remembers **what actually happened** in past sessions.

They're still complementary. But if you only want one — ECC's memory is richer for long-term skill building, claude-mem is better for raw session continuity.