
You're right to be confused — let me be crystal clear once and for all.

---

## The Real Truth

For plugin installs, manually copy only the `rules/` directories you want under `~/.claude/rules/ecc/` — the README says this because **skills don't need to be manually copied.**

---

## Why Skills Are Different from Rules

||Rules|Skills|
|---|---|---|
|How they work|**Always-on** — loaded every session|**On-demand** — Claude pulls them when needed|
|Need manual copy?|✅ Yes|❌ No|
|Plugin install covers it?|❌ No|✅ Yes — already available|

---

## So the Complete Picture

```
Plugin install
├── Agents      ✅ ready
├── Commands    ✅ ready  
├── Hooks       ✅ ready
└── Skills      ✅ ready (on-demand, no copy needed)

Manual step needed
└── Rules only  ← you copy rules/common manually
```

---

## configure-ecc copies skills too — but is it necessary?

Honestly **no** — because skills from the plugin are already accessible to Claude on-demand. `configure-ecc` copies them to `~/.claude/skills/` which just makes them slightly more explicit, but they work either way.

---

## Your Cleanest Path

```bash
# 1. Plugin already installed ✅

# 2. Just copy rules manually — that's all you need
mkdir -p ~/.claude/rules/ecc
cp -r <plugin-path>/rules/common ~/.claude/rules/ecc/

# 3. Per Flutter project
cp -r <plugin-path>/rules/dart .claude/rules/ecc/
```

**Skills = don't worry about. Rules = only thing needing manual copy.** 🙌