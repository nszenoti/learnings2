
**So the full picture is:**

|What|Who does it|Tool used|Automatic?|
|---|---|---|---|
|Save raw transcript|Hook (CLI)|`mempalace mine`|✅ Yes|
|Save decisions/context|Claude (hook prompt)|`mempalace_add_drawer`|✅ Yes|
|Save structured facts|Claude (hook prompt)|`mempalace_kg_add`|✅ Yes|
|Write diary entry|Claude only|`mempalace_diary_write`|❌ Only if instructed|

---

**Now — agent name and diary explained properly:**

Diary is a **named stream** — think of it like a personal log file per agent. When Claude calls: