
# The Muse Suite — Complete Guide

A suite of Claude Code skills for exploring, understanding, and transforming any codebase with intuition and precision.

---

## The Suite at a Glance

|Skill|Job|Trigger words|
|---|---|---|
|`code-muse`|Explore & understand a feature or system|_muse, grok, trace, explore, how does X work, walk me through_|
|`muse-fix`|Diagnose & repair bugs|_broken, bug, error, failing, crash, wrong output_|
|`muse-refactor`|Restructure — same behaviour, better shape|_refactor, extract, decouple, too many responsibilities_|
|`muse-simplify`|Reduce — less code, same meaning|_simplify, verbose, over-engineered, too complex, cleaner_|
|`muse-dedupe`|Find & consolidate duplication|_duplicate, redundant, DRY, same logic, reuse, consolidate_|
|`code-surgeon`|Precise targeted execution|_just change X, surgical, minimal, rename, swap_|

---

## How They Work Together — The Key Thing

Every skill in the suite shares a **Muse Context Block** — a compact handoff summary that carries understanding forward from one skill to the next.

When `code-muse` finishes exploring, it emits:

```
## 🧠 Muse Context
- Feature/Area: checkout flow
- Key Files: checkout.service.ts (orchestration), order.repository.ts (persistence)
- Data Flow: cart → validate → price → persist → emit payment event
- Seams: service / repository boundary is clean; discount logic is not separated
- Fragile Spots: discount + payment logic tangled in checkout.service.ts:180-240
- Surprises: guest checkout skips the user relation entirely — different code path
```

Every subsequent skill reads this block and **skips re-exploration**. By the time you reach `code-surgeon`, Claude already knows the key files, the seams, and the fragile spots from the very first step. No redundant reading, no lost context.

---

## Installation

```bash
# 1. Create the skills directory
mkdir -p ~/.claude/skills

# 2. Unzip each skill into it
cd ~/.claude/skills
unzip ~/Downloads/code-muse.skill
unzip ~/Downloads/muse-fix.skill
unzip ~/Downloads/muse-refactor.skill
unzip ~/Downloads/muse-simplify.skill
unzip ~/Downloads/muse-dedupe.skill
unzip ~/Downloads/code-surgeon.skill

# 3. Verify
ls ~/.claude/skills/
# code-muse/  muse-fix/  muse-refactor/  muse-simplify/  muse-dedupe/  code-surgeon/
```

Each folder contains a `SKILL.md` that Claude Code reads automatically. The `.skill` files can be deleted after unzipping — they're just the delivery format.

---

## Folder Structure

```
~/.claude/skills/
  code-muse/
    SKILL.md
    references/
      exploration-patterns.md     ← how to navigate monorepos, hexagonal, Next.js, etc.
      synthesis-examples.md       ← calibration examples for output style

  muse-fix/
    SKILL.md
    references/
      pipeline-contract.md        ← shared handoff format

  muse-refactor/
    SKILL.md
    references/
      pipeline-contract.md

  muse-simplify/
    SKILL.md
    references/
      pipeline-contract.md

  muse-dedupe/
    SKILL.md
    references/
      pipeline-contract.md
      consolidation-patterns.md   ← extended patterns for complex deduplication

  code-surgeon/
    SKILL.md
    references/
      pipeline-contract.md
```

---

## The Full Flow — End to End

A real example: you've just joined a project and want to understand, fix, and clean up the **checkout feature**.

---

### Step 1 — Understand (`code-muse`)

```
"muse over the checkout feature"
```

Claude traces the flow end to end — entry point, data journey, key files, what's fragile, what's surprising. You get a living mental model, not a dry summary. The Muse Context Block is emitted at the end, carrying this understanding into every step that follows.

**Output:** mental model + Muse Context Block

---

### Step 2 — Fix a bug (`muse-fix`)

While reading, you notice orders sometimes have wrong totals when a discount code is applied.

```
"there's a bug — order total is wrong when a discount code is applied"
```

Claude uses the existing Muse Context (no re-exploration), traces the discount calculation, finds the root cause, fixes precisely. Explains what broke and why so it doesn't happen again.

**Output:** targeted fix + diagnosis explanation

---

### Step 3 — Restructure mixed concerns (`muse-refactor`)

The fix revealed that discount logic and payment logic are tangled inside the same service.

```
"the discount and payment logic are mixed together in checkout.service — refactor the structure"
```

Claude proposes splitting them into separate services with clear boundaries — same behaviour, better shape. Shows you the plan before touching anything. You confirm, it executes.

**Output:** restructured files, unchanged behaviour, clean seams

---

### Step 4 — Reduce noise (`muse-simplify`)

The refactored discount service is still verbose — unnecessary wrappers, redundant null checks, over-abstracted helpers.

```
"simplify the discount service, too much boilerplate"
```

Claude strips the noise, keeps the meaning. Shows before/after for each change. Lines go down, readability goes up, nothing breaks.

**Output:** leaner code, same logic, less cognitive load

---

### Step 5 — Hunt for duplication (`muse-dedupe`)

You suspect the discount calculation exists somewhere else in the codebase too.

```
"check if discount logic is duplicated anywhere else in the codebase"
```

Claude scans across files in layers — by name, by logic shape, by structural pattern. Finds the same calculation living in the quotes module. Recommends extracting a shared `calculateDiscount()` utility. Judges whether the two instances are truly identical or have diverged intentionally before recommending anything.

**Output:** duplication audit + consolidation recommendations with the right practice for each

---

### Step 6 — Precise final change (`code-surgeon`)

Everything is clean. You just need one rename for consistency.

```
"just rename applyPromo to applyDiscount across the codebase, nothing else"
```

Claude finds every occurrence, lists exactly what it's changing, makes only that change. Notes anything else it noticed without touching it.

**Output:** minimal diff, zero collateral, a note-pad of things spotted but not changed

---

## The Natural Pipeline

You don't use all six every time — just the ones the situation calls for. The most common paths:

```
# Exploring a new area
code-muse → done

# Found a bug while exploring
code-muse → muse-fix → done

# Messy feature that needs a full cleanup pass
code-muse → muse-fix → muse-refactor → muse-simplify → muse-dedupe → done

# Quick targeted change, area already understood
code-surgeon → done

# Suspected duplication across the codebase
code-muse → muse-dedupe → code-surgeon (to execute the consolidation)
```

---

## What Each Skill Actually Does

### `code-muse` — The Explorer

Navigates the codebase with curiosity. Reads entry points, follows data across layers, notices patterns and surprises, then synthesises an intuitive mental model. Output feels like a smart colleague explaining the code over coffee — vivid, concrete, honest about complexity. Always ends with a Muse Context Block for the skills downstream.

### `muse-fix` — The Debugger

Disciplined bug diagnosis — not "change things until it works" but trace the failure, find the root cause, fix precisely, explain what broke and why. Reads stack traces, follows the wrong value backwards to where it diverged, checks blast radius after fixing.

### `muse-refactor` — The Architect

Finds structural problems — god files, mixed concerns, leaky abstractions, wrong-layer logic — and proposes a cleaner shape. Always shows the plan before executing. Never changes public interfaces without flagging it. Leaves the code doing the same thing, just making more sense.

### `muse-simplify` — The Editor

Removes noise within the existing structure. Unnecessary abstractions, verbose patterns, defensive code guarding against problems that don't exist, pattern cargo-cult. The signal- to-noise ratio goes up. The structure stays the same. Nothing breaks.

### `muse-dedupe` — The Hunter

Scans the codebase in three layers: name duplication, logic duplication, structural duplication. Judges each finding — is this truly the same thing, or just similar? Recommends the _right_ consolidation practice (extract utility, base class, guard, hook, repository method, options object) not just "make a function". Knows when _not_ to consolidate — forced deduplication of intentionally different code is worse than the duplication was.

### `code-surgeon` — The Executor

Makes the smallest possible change. Defines the incision precisely before cutting. Checks for other affected sites. Makes the change. Verifies. Delivers a note-pad of things noticed but deliberately not touched. Used for renames, value swaps, single-site fixes, anything where scope discipline matters.

---

## Works Best When

- You give a **specific enough ask** — "explore the auth flow" beats "explore the app"
- You're in the **right directory** when running Claude Code
- The codebase has a **recognisable structure** — feature folders, layered, MVC, etc.
- You **let muse go first** before asking for changes — the context it builds makes every downstream skill faster and more accurate

## Limitations to Know

- On very large codebases (100k+ lines) — scope it down to a feature or module first
- The skills guide Claude's _process_, not its intelligence — they make it structured and thorough, but Claude still does the thinking
- If a codebase has no clear conventions, `code-muse` will tell you that honestly rather than pretending to find structure that isn't there

---

## Quick Reference Card

```
Exploring something new          →  code-muse
Something is broken              →  muse-fix
Structure is a mess              →  muse-refactor
Code is too verbose/complex      →  muse-simplify
Same logic in multiple places    →  muse-dedupe
Precise targeted change          →  code-surgeon

After muse, to act on findings   →  any of the above — context carries forward
```

### The Key Thing

Each step **carries context forward** — that's the Muse Context Block working. By step 3, Claude already knows the key files, the seams, the fragile spots from step 1. It doesn't re-read the whole codebase each time.

So the flow is naturally:

```
muse → fix → refactor → simplify → dedupe → surgeon
(understand) (repair) (restructure) (reduce) (consolidate) (execute)
```

You don't have to use all of them every time — just the ones the situation calls for.

```
~/.claude/skills/
  code-muse/       ← explore
  muse-audit/      ← audit quality  ← new
  muse-fix/        ← repair
  muse-refactor/   ← restructure
  muse-simplify/   ← reduce
  muse-dedupe/     ← consolidate
  code-surgeon/    ← execute
```

---
### The honest mental model

Think of the suite like this:

```
code-muse    →   understand what exists
muse-audit   →   judge how good it is
─────────────────────────────────────
muse-fix         →   repair
muse-refactor    →   restructure      act on the findings
muse-simplify    →   reduce
muse-dedupe      →   consolidate
─────────────────────────────────────
code-surgeon →   execute precisely
```

`code-muse` and `muse-audit` are the **read layer** — they produce understanding and judgement. The four middle skills are the **change layer** — they act. `code-surgeon` is the **precision executor** at the end.

So `muse-audit` is independent enough to use alone, but naturally pairs with `code-muse` before and the change skills after.