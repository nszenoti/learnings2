
Yes, exactly.

**Drawer = a chunk of verbatim content.** One conversation exchange, one file section, one doc paragraph — whatever the miner split it into.

---

And yes — your second point is exactly right.

Think of every drawer having multiple metadata dimensions attached to it in ChromaDB:

```
drawer_id: D-007
content:   "Kai decided to switch to GraphQL..."  ← verbatim text
---
wing:      driftwood              ← project dimension
room:      auth-migration         ← topic dimension
entity:    Kai                    ← person dimension
type:      DECISION               ← general extraction dimension
emotion:   determ+excite          ← emotional dimension
timestamp: 2026-04-14
```

Each dimension is an independent filter axis at search time:

```bash
# by topic
mempalace search "GraphQL" --room auth-migration

# by person
mempalace search "GraphQL" --entity Kai

# by memory type
mempalace search "GraphQL" --type DECISION
```

---

So the full picture of what mining builds is:

|Dimension|Source|
|---|---|
|wing / room|folder structure detected at `init`|
|entity|`known_entities.json` from `init`|
|type (decision/preference/milestone/problem/emotion)|`--extract general` during `mine`|
|AAAK pointer|`dialect.py` compression|
|vector embedding|ChromaDB for semantic search|

All on the same drawer. All independently queryable. That's the index.