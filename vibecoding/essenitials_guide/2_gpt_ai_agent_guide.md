
Below is a **no-fluff, field-tested guide** to using an **AI coding agent effectively**, with **Claude Code** as the reference point — but **everything here generalizes** to Cursor, Copilot, Codeium, etc.

This is written assuming **you already code well** and want **maximum leverage**, not magic.

---

# 🧠 Mental Model (most important)

**AI agent ≠ junior dev.  
AI agent = extremely fast, literal, context-limited compiler + reviewer.**

If you treat it like:

- ❌ “build this app” → you’ll get garbage
    
- ✅ “operate on _this bounded context_ with _these constraints_” → gold
    

---

# 1️⃣ One-Time Setup (critical, often skipped)

## A. Give it a **System Contract**

Always start a session / repo with a contract like this:

```
You are a coding agent.
Principles:
- Prefer correctness > cleverness
- Ask clarifying questions if requirements are ambiguous
- Do not invent APIs or files
- Follow existing project conventions
- Keep changes minimal and reversible
- Output diffs or files, not explanations, unless asked
```

👉 This single block eliminates ~50% hallucinations.

---

## B. Repo Hygiene (Agent-friendly structure)

```
/docs
  architecture.md
  decisions.md        # ADRs
  conventions.md
/src
/tests
```

**Why**: Agents reason _way_ better when intent is explicit.

> If something is not written down, the agent will guess.

---

# 2️⃣ The Golden Workflow (Use this every time)

### 🔁 The 4-Step Loop

#### 1. **Orient**

```
Read only:
- docs/architecture.md
- src/auth/*
Explain how auth works in 5 bullets.
Do not suggest changes.
```

⛔ Never skip this.  
You’re aligning mental models.

---

#### 2. **Constrain**

```
Task:
- Add refresh-token rotation

Constraints:
- No new dependencies
- Follow existing AuthBloc pattern
- Mobile + Web compatible
- No breaking API changes
```

Agents thrive on constraints.

---

#### 3. **Execute in slices**

Instead of:

> “Implement refresh token rotation”

Do:

```
Step 1: Propose changes (files + responsibilities only)
Step 2: Implement token storage
Step 3: Update interceptor
Step 4: Add tests
```

This prevents cascading mistakes.

---

#### 4. **Verify**

```
Now review your own changes for:
- edge cases
- concurrency issues
- security regressions
```

Yes — make the agent audit itself.

---

# 3️⃣ Prompt Patterns That Actually Work

## A. **Diff-First Prompt** (🔥 best for real projects)

```
Modify only:
- src/network/auth_interceptor.dart

Output:
- unified diff
- no commentary
```

Why it works:

- Prevents scope creep
    
- Easy to review
    
- Git-friendly
    

---

## B. **Design Before Code**

```
Before coding:
- List invariants
- List failure modes
- List assumptions
Then implement.
```

This forces reasoning before generation.

---

## C. **Anti-Hallucination Guard**

```
If any required function, type, or API is missing:
- stop
- ask explicitly
```

Use this **every time**.

---

## D. **Explain Like a Debugger**

```
Explain this code as:
- data flow
- control flow
- state changes
No refactoring suggestions.
```

Great for understanding legacy code fast.

---

# 4️⃣ Config & Agent Control (Practical)

## A. Context Control

- Don’t dump entire repos
    
- Feed **only relevant folders**
    
- Refresh context after large changes
    

Rule:

> If _you_ wouldn’t read it, the agent shouldn’t either.

---

## B. Long Tasks → Session Reset

If:

- responses degrade
    
- agent “forgets” constraints
    

➡️ **Stop. New session. Re-apply contract.**

Agents don’t recover well from bad context.

---

## C. Temperature / Style Control (implicit)

Even without explicit knobs, you can steer style:

```
Be conservative.
Prefer explicit over abstract.
Avoid meta-programming.
```

Works surprisingly well.

---

# 5️⃣ Where AI Agents Shine (and where they don’t)

## ✅ Excellent At

- Boilerplate with constraints
    
- Refactoring with clear rules
    
- Test generation (after code exists)
    
- Cross-platform parity (Android/iOS/Web)
    
- Code reviews & audits
    

## ❌ Weak At

- Vague product decisions
    
- Implicit business logic
    
- “Best architecture” debates
    
- Deep async/concurrency bugs (needs human)
    

Use it as **force multiplier**, not decision maker.

---

# 6️⃣ Advanced Power Moves 🧩

## A. Persist Knowledge (you already hinted this 👍)

After finishing a feature:

```
docs/feature-notes/<feature>.md
- Context
- Constraints
- Gotchas
- Final decisions
```

Next time, the agent ramps instantly.

---

## B. Agent as Gatekeeper

Before PR merge:

```
Review this PR as:
- security engineer
- performance engineer
- platform-specific reviewer (Android/iOS/Web)
```

Different lenses → real value.

---

## C. Rubber-Duck Prompt

When stuck:

```
I am stuck.
Ask me questions one by one until the problem is clear.
Do not suggest solutions yet.
```

Shockingly effective.

---

# 7️⃣ Minimal Daily Cheat Sheet 🧠

```
1. Set contract
2. Orient agent
3. Constrain hard
4. Work in slices
5. Diff-based output
6. Self-review
7. Persist learnings
```

Follow this → **2–5× productivity is realistic**, not hype.

---

If you want next:

- a **Claude-specific command cheat sheet**
    
- a **.claude.md / agent.md template**
    
- or a **real workflow for Flutter / backend / infra**
    

Say the word.