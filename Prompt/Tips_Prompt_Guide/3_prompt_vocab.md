
Ah, for **prompt vocabulary** you want a compact "command language" that helps you express intent with very few tokens.

# Prompt Vocabulary Handbook

## Explain

|Normal|Better|
|---|---|
|Explain|Clarify|
|Teach|Instruct|
|Describe|Elaborate|
|Simplify|Distill|
|Summarize|Condense|

Examples:

```text
Explain Kubernetes.
```

```text
Distill this article.
```

```text
Condense into 5 bullets.
```

---

# Analyze

|Normal|Better|Advanced|
|---|---|---|
|Analyze|Examine|Deconstruct|
|Check|Evaluate|Assess|
|Compare|Contrast|Benchmark|
|Review|Audit|Scrutinize|

Examples:

```text
Audit this architecture.
```

```text
Deconstruct this design.
```

```text
Benchmark Koin vs Hilt.
```

---

# Improve

|Normal|Better|Advanced|
|---|---|---|
|Improve|Refine|Optimize|
|Fix|Correct|Remediate|
|Rewrite|Refactor|Restructure|
|Clean|Simplify|Streamline|

Examples:

```text
Refactor for readability.
```

```text
Optimize for performance.
```

```text
Streamline this workflow.
```

---

# Learning

|Intent|Prompt Word|
|---|---|
|Beginner|ELI5|
|Practical|Hands-on|
|Deep understanding|First principles|
|Fast learning|Crash course|
|Memorization|Cheat sheet|
|Revision|Recap|
|Interview prep|Drill|

Examples:

```text
ELI5 Docker.
```

```text
Teach from first principles.
```

```text
Docker crash course.
```

---

# Scope

|Meaning|Word|
|---|---|
|Important only|Essentials|
|Short version|TLDR|
|Detailed|Comprehensive|
|Stepwise|Incremental|
|Big picture|Overview|
|Deep dive|In-depth|

Examples:

```text
TLDR.
```

```text
Comprehensive comparison.
```

```text
Start with overview.
```

---

# Output Format

|Want|Keyword|
|---|---|
|Table|Tabulate|
|Checklist|Checklist|
|Bullets|Bulletize|
|Roadmap|Roadmap|
|Diagram|Visualize|
|Notes|Notes|
|Cheat sheet|Cheat sheet|

Examples:

```text
Output: checklist.
```

```text
Tabulate differences.
```

```text
Roadmap: Android → AI.
```

---

# Thinking Style

|Intent|Keyword|
|---|---|
|Logical|Reason systematically|
|Practical|Be pragmatic|
|Critical|Critique|
|Strategic|Think long-term|
|Creative|Brainstorm|
|Objective|Be impartial|

Examples:

```text
Critique this design.
```

```text
Be pragmatic.
```

```text
Think long-term.
```

---

# Constraints

|Meaning|Prompt|
|---|---|
|Concise|Concise|
|No fluff|Direct|
|Only facts|Factual|
|Beginner friendly|Beginner-friendly|
|Advanced|Expert-level|
|Real world|Practical|
|Actionable|Actionable|

Examples:

```text
Direct. Actionable.
```

```text
Expert-level.
```

```text
Practical examples only.
```

---

# High-Leverage Prompt Verbs

If you memorize just these 20, you'll cover most prompting:

```text
Explain
Clarify
Summarize
Condense
Analyze
Compare
Evaluate
Review
Audit
Critique
Refactor
Optimize
Simplify
Generate
Draft
Brainstorm
Prioritize
Tabulate
Visualize
Roadmap
```

Then your prompts become very compact:

```text
Audit this codebase.
Focus: maintainability.
Output: prioritized checklist.
```

```text
Explain OAuth.
Audience: beginner.
Output: analogy + diagram.
```

```text
Roadmap: Linux for DevOps.
Constraints: practical, 30 min/day.
```

That's essentially a **prompting vocabulary**: a small set of verbs, modifiers, and output keywords that replace long conversational instructions.