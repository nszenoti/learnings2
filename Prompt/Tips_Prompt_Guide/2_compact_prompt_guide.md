
A good mental model:

> **Write prompts like a Jira ticket, not like an email.**

## 1. Ask for the outcome, not the journey

❌ Verbose

> I am trying to understand Kubernetes and there are many concepts that confuse me. Could you explain it in a way that a beginner can understand?

✅ Compact

```text
Explain Kubernetes.
Audience: beginner.
Output: simple analogy + examples.
```

---

## 2. Use labels instead of sentences

❌

> I am an experienced Android developer but new to iOS and would like comparisons.

✅

```text
Compare iOS vs Android.
Audience: Android developer.
Focus: architecture, lifecycle, DI.
```

---

## 3. Replace paragraphs with keywords

❌

> Please focus mainly on performance because I think there might be some inefficiencies.

✅

```text
Focus: performance.
```

---

## 4. Use imperative verbs

Instead of:

❌

> Can you help me understand...

Use:

✅

```text
Explain
Compare
Review
Analyze
Summarize
Refactor
Generate
Optimize
Critique
```

Examples:

```text
Review this code.
```

```text
Analyze this architecture.
```

```text
Summarize this article.
```

---

## 5. Specify output format upfront

❌

> Explain dependency injection.

✅

```text
Explain dependency injection.
Output: bullets.
Max: 10 points.
```

or

```text
Explain dependency injection.
Output: table.
```

---

## 6. Give constraints as tags

❌

> Please keep the explanation concise and avoid advanced terminology.

✅

```text
Style: concise.
Audience: beginner.
```

---

## 7. Separate facts from instructions

❌

> I use macOS and want to learn Linux because I want to move into DevOps.

✅

```text
Context: macOS user.
Goal: learn Linux for DevOps.
Create roadmap.
```

---

# Common transformations

### Learning

❌

> I want to learn Docker from scratch and eventually use it in real projects.

✅

```text
Create Docker roadmap.
Level: beginner.
Goal: production usage.
Duration: 30 days.
```

---

### Code Review

❌

> Can you look at my code and tell me if there are any issues?

✅

```text
Review code.
Focus: bugs, performance, maintainability.
Output: prioritized findings.
```

---

### Career

❌

> I am currently doing Android development and want to transition into AI.

✅

```text
Roadmap: Android → AI Engineer.
Background: Android developer.
Timeline: 12 months.
```

---

### Research

❌

> Can you tell me everything about Claude Code, ECC, memory systems, plugins and how they work together?

✅

```text
Explain Claude Code ecosystem.
Cover:
- ECC
- Memory
- Rules
- Skills
Output: architecture diagram + workflow.
```

---

# High Signal Template

For 90% of tasks:

```text
Task: <what>

Context: <only relevant info>

Focus:
- x
- y
- z

Constraints:
- concise
- beginner
- practical

Output:
- bullets
- table
- checklist
```

Example:

```text
Task: Learn Linux

Context: macOS developer

Focus:
- terminal
- filesystem
- permissions

Constraints:
- practical
- 30 min/day

Output:
- 30 day roadmap
- daily exercises
```

---

# Ultra-Compact Power Prompts

These often work surprisingly well:

```text
ELI5: Kubernetes
```

```text
Compare: Koin vs Hilt
```

```text
Review: attached code
```

```text
Refactor: readability first
```

```text
Roadmap: Android → AI
```

```text
Cheat sheet: Git rebase
```

```text
Checklist: Android app release
```

```text
Pros/Cons: Claude Code vs Codex
```

```text
Explain like mentor, not textbook.
```

The biggest prompt optimization is usually not making prompts shorter—it's **converting prose into structured fields (Task, Context, Focus, Constraints, Output)**. That often cuts prompt length by 50–80% while improving results.