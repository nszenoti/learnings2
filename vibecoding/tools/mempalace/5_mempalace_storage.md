
**mempalace has 3 types of memory storage:**

| Type                | What it stores                                                       | Tool                    |
| ------------------- | -------------------------------------------------------------------- | ----------------------- |
| **Drawer**          | Verbatim content — code, decisions, facts                            | `mempalace_add_drawer`  |
| **Knowledge Graph** | Structured facts with time windows — "X uses Y", "Z decided on date" | `mempalace_kg_add`      |
| **Diary**           | Agent's own observations, findings, patterns across sessions         | `mempalace_diary_write` |


---

```md
## Memory Protocol

You are agent: "claude"

AFTER EACH SESSION:
Call mempalace_diary_write with:
- agent_name: "claude"  
- entry: summary of what happened, decisions made, problems solved
```

---

```
## Memory Protocol

You are agent: "claude"

ON SESSION START:
- Call mempalace_status to load the palace
- Call mempalace_search for context relevant to current task

DURING SESSION:
- Call mempalace_add_drawer for important decisions/code
- Call mempalace_kg_add for facts ("X uses Y", "Z was decided")

AFTER EACH SESSION:
- Call mempalace_diary_write with agent_name "claude"
  recording what happened, what you learned, what matters
```