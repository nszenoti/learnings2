
Perfect 👍  
Below is **everything you asked for**, **practical**, **copy-paste ready**, and **Flutter-specific**.

I’ll give you **all 3**, in this order:

1. **Claude Code command cheat sheet (daily-use)**
    
2. **`.claude.md / agent.md` production-grade template**
    
3. **End-to-end Flutter workflow using AI agent (realistic, no fluff)**
    

Reference agent: **Claude Code**  
(works almost identically for Cursor / Copilot Chat / Codeium)

---

# 1️⃣ Claude Code – Command Cheat Sheet (Daily Use)

These are **battle-tested prompts**, not theory.

---

## 🔹 Session Bootstrap (ALWAYS do this)

```text
You are a coding agent.

Rules:
- Prefer correctness over cleverness
- Follow existing project conventions strictly
- Do not invent APIs, files, or packages
- Ask before making assumptions
- Keep changes minimal and reversible
- Output diffs or files only unless asked
```

📌 Paste this **first message of every session**

---

## 🔹 Context Alignment (mandatory)

```text
Read only:
- docs/architecture.md
- docs/conventions.md
- lib/auth/**

Explain:
- high-level flow
- key abstractions
- invariants

No suggestions yet.
```

👉 Prevents 80% wrong implementations.

---

## 🔹 Safe Code Modification (Diff-first)

```text
Modify only:
- lib/network/auth_interceptor.dart

Task:
- Handle refresh token rotation

Constraints:
- No new dependencies
- Flutter Web + Mobile compatible

Output:
- unified diff
- no explanation
```

---

## 🔹 Refactoring (Non-breaking)

```text
Refactor with rules:
- No behavior change
- No public API change
- Preserve formatting style
- Improve readability only
```

---

## 🔹 Test Generation (after code exists)

```text
Generate tests for:
- happy path
- token expiry
- refresh failure

Framework:
- flutter_test
- mocktail

Do not modify production code.
```

---

## 🔹 Debugging Prompt (gold)

```text
Given this bug:
- observed behavior
- expected behavior

Analyze:
1. possible causes
2. most likely root cause
3. minimal fix

Do not code yet.
```

---

## 🔹 Self-Review (must-use before PR)

```text
Review your changes for:
- race conditions
- async issues
- platform differences (Android/iOS/Web)
- security regressions
```

---

# 2️⃣ `.claude.md` / `agent.md` (Drop-in Template)

Create **one** of these at repo root:

```
.claude.md
```

### ✅ Production-Grade Template

```md
# AI Agent Instructions

## Role
You are an AI coding agent assisting with this Flutter project.

## Global Principles
- Be conservative and explicit
- Do not invent files, APIs, or dependencies
- Respect existing architecture and naming
- Ask clarifying questions when unsure
- Prefer diffs over full files
- Keep changes minimal and scoped

## Tech Stack
- Flutter (Mobile + Web)
- Dart
- BLoC / Cubit (if present)
- Dio / http (as used)
- go_router (if present)

## Architecture
- Feature-first structure
- Business logic isolated from UI
- Platform-specific code via abstraction
- No direct IO in UI layer

## Async & State Rules
- Avoid side effects in build()
- No async work in constructors
- Explicit error handling (no silent catches)
- Cancel streams/subscriptions properly

## Platform Constraints
- Android: scoped storage aware
- iOS: no background assumptions
- Web: no dart:io usage

## Testing
- Prefer unit tests for logic
- Widget tests for UI
- No golden tests unless specified

## Output Rules
- Default to unified diffs
- No explanations unless asked
- If blocked, stop and ask
```

📌 This single file dramatically improves agent quality.

---

# 3️⃣ Flutter-Specific AI Workflow (REAL WORLD)

This is how you use AI **daily** while building Flutter apps.

---

## 🧱 Recommended Flutter Repo Structure

```text
lib/
  core/
    network/
    storage/
    platform/
  features/
    auth/
      bloc/
      data/
      ui/
docs/
  architecture.md
  feature-notes/
.claude.md
```

Agents perform best with **feature isolation**.

---

## 🔁 Standard Flutter Feature Workflow (with AI)

### Step 1: Feature Orientation

```text
Read:
- lib/features/auth/**
Explain:
- data flow
- state transitions
- platform assumptions
```

---

### Step 2: Explicit Constraints (Flutter-specific)

```text
Feature: token refresh

Constraints:
- No dart:io in shared code
- Web compatible
- Uses existing Dio instance
- No global mutable state
```

---

### Step 3: Slice the Work (VERY important)

```text
Implement in steps:
1. Identify required abstractions
2. Update token storage logic
3. Update network interceptor
4. Update AuthBloc
5. Add tests
```

Never ask AI to do all at once.

---

### Step 4: Platform Guard (Flutter-only trick)

```text
Check behavior for:
- Android background resume
- iOS app kill + relaunch
- Web page refresh
```

This catches subtle bugs.

---

## 🧠 Flutter Power Prompts (Steal These)

### 🧩 Async Safety

```text
Audit this code for:
- unawaited futures
- stream leaks
- race conditions
```

### 🧩 Build Method Safety

```text
Verify:
- no side effects in build()
- no async calls in widgets
```

### 🧩 go_router / Navigation

```text
Validate navigation for:
- deep links
- browser refresh
- auth redirect loops
```

### 🧩 Cross-Platform IO

```text
Ensure:
- no dart:io used in shared layers
- platform-specific code is abstracted
```

---

## 🗂 Persist Feature Knowledge (YOU WERE RIGHT)

After finishing a feature:

```
docs/feature-notes/auth-refresh.md
```

```md
## Context
Why refresh tokens were implemented

## Constraints
- Web compatible
- No new deps

## Gotchas
- Dio retry loops
- Concurrent refresh calls

## Decisions
- Single-flight refresh
- Mutex-based locking
```

Next AI session = instant context recovery.

---

# 🔥 Final Truth (No Marketing BS)

If you:

- ❌ treat AI like “build app for me” → chaos
    
- ✅ treat AI like **a constrained compiler + reviewer** → massive leverage
    

With this setup:

- **2–4× speed** is realistic
    
- **Bug rate goes down**
    
- **Mental load drops**
    

---

### Want next?

I can give you:

- **Flutter-specific `.cursor/rules` equivalent**
    
- **AI-driven PR checklist**
    
- **Agent patterns for BLoC, Riverpod, Clean Arch**
    
- **How to chain agents (design → code → review)**
    

Just tell me 👌