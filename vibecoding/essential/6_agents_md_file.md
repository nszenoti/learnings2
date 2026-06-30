
    Yes, **system rules are generally respected across coding agents**, but with important caveats. Here's the reality:

---

## Cross-Agent Rule Compatibility

| Agent | Rules File | Respects Other Agents' Rules? | Notes |
|-------|-----------|------------------------------|-------|
| **Claude Code** | `CLAUDE.md` | ✅ Reads `.cursorrules` if present | Prioritizes `CLAUDE.md` |
| **Cursor** | `.cursorrules` | ❌ Ignores `CLAUDE.md` | Uses only Cursor format |
| **GitHub Copilot** | `copilot-instructions.md` | ❌ Own format only | Workspace scoped |
| **Windsurf** | `.windsurfrules` | ❌ Own format only | Similar to Cursor |
| **Aider** | `CONVENTIONS.md` | ⚠️ Partial | Uses conventions file |
| **Verdent** | Unknown | ❓ | Likely proprietary |

---

## The Core Issue

**No universal standard exists.** Each agent:

1. **Looks for its own specific file**
2. **May not recognize other formats**
3. **Prioritizes its native instructions**

---

## Verdent Specifically

Since **Verdent** is less common, let me search for how it handles rules: 
     Perfect! Now I have the complete picture. Here's the **definitive answer** on Verdent and cross-agent rule compatibility:

---

## Verdent Specifics

| Aspect | Details |
|--------|---------|
| **Rules File** | `AGENTS.md` (project root) |
| **User Rules** | Settings → User Rules (global) |
| **Priority** | `AGENTS.md` > Workspace Settings > User Rules > Defaults |

**Verdent's Priority Order** :
1. **Project Rules (`AGENTS.md`)** — Highest priority
2. **Workspace Settings** — Application-level
3. **User Rules** — Global preferences
4. **Default Settings** — Built-in defaults

---

## Cross-Agent Compatibility Reality

| If You Have | Claude Code | Cursor | Verdent | Copilot |
|-------------|-------------|--------|---------|---------|
| `CLAUDE.md` | ✅ Native | ❌ Ignores | ⚠️ May read* | ❌ Ignores |
| `.cursorrules` | ⚠️ May read* | ✅ Native | ⚠️ May read* | ❌ Ignores |
| `AGENTS.md` | ⚠️ May read* | ❌ Ignores | ✅ Native | ⚠️ May read* |
| `copilot-instructions.md` | ❌ Ignores | ❌ Ignores | ❌ Ignores | ✅ Native |

*Some agents may incidentally read other files if explicitly referenced, but **no guarantee of proper interpretation**.

---

## The Hard Truth

> **There is NO universal standard.** Each agent has its own format.

### What This Means

| Scenario | Outcome |
|----------|---------|
| Put `CLAUDE.md` in Verdent project | Verdent **might** see it, but prioritizes `AGENTS.md` |
| Put `.cursorrules` in Claude Code | Claude **might** see it, but prioritizes `CLAUDE.md` |
| Use `AGENTS.md` everywhere | Only Verdent treats it as native; others ignore |

---

## Practical Strategy

### Option 1: **Primary Agent + Bridge Files** (Recommended)

Pick one primary agent, maintain its native file, and create **minimal bridge files** for others:

```
project-root/
├── CLAUDE.md              # Primary: Claude Code
├── .cursorrules           # Bridge: Cursor (copy key points)
├── AGENTS.md              # Bridge: Verdent (copy key points)
└── .github/copilot-instructions.md  # Bridge: Copilot
```

**Automation**: Use a script to sync common sections across files.

### Option 2: **Generic `AGENTS.md` + Agent-Specific Overrides**

Since `AGENTS.md` is emerging as a **pseudo-standard**  (used by Verdent, Codex, and some Claude setups):

```
project-root/
├── AGENTS.md              # Generic rules (all agents)
├── .claude/CLAUDE.md      # Claude-specific enhancements
├── .cursorrules           # Cursor-specific enhancements
└── .verdent/              # Verdent-specific if needed
```

### Option 3: **Symlink Strategy** (Unix/Mac)

```bash
# Make all agents point to single source of truth
ln -s AGENTS.md CLAUDE.md
ln -s AGENTS.md .cursorrules
```

⚠️ Risk: Agents may misinterpret formats they don't natively support.

---

## Content Compatibility Matrix

| Rule Type | Universal? | Notes |
|-----------|-----------|-------|
| "Use TypeScript strict mode" | ✅ Yes | Simple constraints work everywhere |
| "Follow @src/patterns/" | ⚠️ Partial | `@` syntax varies by agent |
| "Run `npm test` before done" | ✅ Yes | Command strings are portable |
| "Use BLoC pattern" | ✅ Yes | Architectural patterns are portable |
| Complex frontmatter/metadata | ❌ No | Agent-specific parsing |

---

## Verdict on Your Question

> *"Will Verdent respect rules regardless of coding agent?"*

**No — not automatically.**

| Agent | Respects |
|-------|----------|
| **Verdent** | `AGENTS.md` (native), Settings User Rules |
| **Claude Code** | `CLAUDE.md` (native), may glance at others |
| **Cursor** | `.cursorrules` (native), ignores others |
| **Copilot** | `copilot-instructions.md` (native) |

**For true cross-agent compatibility**, you must either:
1. **Maintain separate files** for each agent
2. **Use `AGENTS.md` as lowest common denominator** (Verdent, some Codex, some Claude setups)
3. **Accept that only the native file will be fully respected**

---

## Quick Reference: Agent File Formats

| Agent | File | Format | Key Feature |
|-------|------|--------|-------------|
| Claude Code | `CLAUDE.md` | Markdown | `@file` references |
| Cursor | `.cursorrules` | Markdown | Simple, no frontmatter |
| Verdent | `AGENTS.md` | Markdown | Priority hierarchy |
| Copilot | `copilot-instructions.md` | Markdown | GitHub integration |
| Windsurf | `.windsurfrules` | Markdown | Similar to Cursor |
| Aider | `CONVENTIONS.md` | Markdown | Conventions focus |

**Bottom line**: Rules are **agent-native**, not universal. Plan accordingly.