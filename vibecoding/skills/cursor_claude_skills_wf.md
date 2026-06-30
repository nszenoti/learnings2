
# Cursor & Claude Code — Guidelines & Practices

---

## Mental Model First

Think of both tools as having **3 layers**:

```
Layer 1 — Always loaded       → project identity, stack, conventions
Layer 2 — Context-triggered   → loads when relevant files/topics match
Layer 3 — Manual/explicit     → you invoke it on demand
```

Every file type in both tools maps to one of these layers.

---

## CURSOR

### The 4 Rule Types (`.cursor/rules/*.mdc`)

|Type|How It's Set|When It Loads|Use For|
|---|---|---|---|
|**Always**|`alwaysApply: true`|Every session, every file|Project identity, global conventions|
|**Auto-Attach**|`globs: src/**/*.dart`, `alwaysApply: false`|Only when matched file is open|File-type or folder-specific rules|
|**Agent**|`description` set, no globs|AI decides when relevant|Domain knowledge Claude pulls in|
|**Manual**|No description, no globs, no alwaysApply|Only when you @mention it|Reference docs, rarely used guides|

### Decision Flow

```
Is this something that should ALWAYS be in context?
├── Yes → alwaysApply: true   (e.g. project stack, code style)
└── No
    ├── Tied to specific files/folders?
    │   └── Yes → globs: (e.g. **/*.dart, lib/features/**)
    └── No
        ├── AI should decide when it's relevant?
        │   └── Yes → Agent type (write a clear description)
        └── Only needed on demand?
            └── Manual → no metadata, @mention it yourself
```

### Cursor Best Practices

- One concern per `.mdc` file — don't mix "Flutter conventions" with "setup steps"
- Keep each rule under 500 lines — split if it grows
- `alwaysApply: true` rules cost tokens every session — keep them lean
- Use `@filename.dart` inside rules to anchor them to real files
- `.cursorrules` (root file) is deprecated — use `.cursor/rules/` instead
- As of Cursor 2.2, rules are **folders** with a `RULE.md` inside, not just `.mdc` files

### Cursor File Map

```
.cursor/
└── rules/
    ├── project-conventions/     # alwaysApply: true — stack, architecture, naming
    ├── dart-style/              # globs: **/*.dart — Dart-specific patterns
    ├── widget-patterns/         # globs: lib/widgets/** — widget rules
    ├── local-setup/             # Agent type — triggers on "set up", "prepare"
    └── firebase-guide/          # Manual — @mention when needed
```

---

## CLAUDE CODE

### The File Types

|File|Scope|When Loaded|Use For|
|---|---|---|---|
|`CLAUDE.md` (root)|Project-wide|Every session, always|Project identity, non-negotiables|
|`CLAUDE.md` (nested)|Folder-scoped|When Claude accesses that folder|Folder-specific context|
|`.claude/skills/<name>/SKILL.md`|Project-level|Auto by description OR `/name` command|Task workflows, domain knowledge|
|`~/.claude/skills/<name>/SKILL.md`|Global|Same, but across all projects|Personal reusable workflows|

### Decision Flow

```
Should this always be in context for every session?
├── Yes → CLAUDE.md
└── No
    ├── Tied to a specific folder (e.g. lib/features/)?
    │   └── Yes → nested CLAUDE.md in that folder
    └── Is it a specific task or domain?
        ├── Do you want Claude to auto-detect when to use it?
        │   └── Yes → Skill (strong description in frontmatter)
        ├── Do you want explicit /command control?
        │   └── Yes → Skill (name becomes /command automatically)
        └── Used across all your projects?
            └── Yes → Global skill in ~/.claude/skills/
```

### Claude Code Best Practices

- `CLAUDE.md` is always in context — every token counts, keep it short
- Don't put task steps in `CLAUDE.md` — that's what Skills are for
- Skill `description` is what Claude reads to decide when to auto-invoke — write it precisely
- Skills lazy-load: only the description is in context until invoked (token efficient)
- Since v2.1.3 slash commands merged into Skills — one `SKILL.md` gives you both auto-invoke AND `/command`
- Skills stored globally (`~/.claude/skills/`) work across all projects — great for personal workflows
- If you have too many skills, Claude may hit a context budget — run `/context` to check

### Claude Code File Map

```
project/
├── CLAUDE.md                          # Always loaded — project overview, stack
├── lib/
│   └── features/
│       └── CLAUDE.md                  # Nested — only loaded when Claude touches this folder
└── .claude/
    └── skills/
        ├── local-setup/
        │   └── SKILL.md               # /local-setup → runs setup steps
        ├── firebase-config/
        │   └── SKILL.md               # auto-invoked when Firebase topics come up
        └── pr-review/
            └── SKILL.md               # /pr-review → manual invocation

~/.claude/
└── skills/
    └── flutter-conventions/
        └── SKILL.md                   # Global — applies to ALL your Flutter projects
```

---

## Side-by-Side Comparison

|Concept|Cursor|Claude Code|
|---|---|---|
|Always-on project context|`alwaysApply: true` rule|`CLAUDE.md`|
|Folder-scoped context|`globs:` rule scoped to path|Nested `CLAUDE.md`|
|AI auto-detects & applies|Agent-type rule (description only)|Skill with descriptive frontmatter|
|You invoke manually|Manual rule (`@mention`)|`/skill-name` command|
|Global (all projects)|User Rules in Cursor Settings|`~/.claude/skills/`|
|Shared with team|`.cursor/rules/` (commit to git)|`.claude/skills/` (commit to git)|

---

## The Golden Rules

**Cursor:**

> If it's always true → `alwaysApply`. If it's file-specific → `globs`. If AI should decide → Agent. If you'll ask for it → Manual.

**Claude Code:**

> If it's always true → `CLAUDE.md`. If it's a task → Skill. If it's personal → Global skill. Keep `CLAUDE.md` short — it costs tokens every time.

**Both:**

> Shared logic (like a setup script) lives in `scripts/` — both AIs call it. Don't duplicate the logic itself inside each tool's config.