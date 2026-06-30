
# ⚡ Ultimate AI Coding Agent — Prompt Library & Resource Guide

> **Coverage Goal: 90–95% of real-world coding tasks**  
> Sources: Anthropic Docs · OpenAI · GitHub · MIT Sloan · Community Research

---

## 📚 Table of Contents

1. [The Golden Formula](https://claude.ai/chat/63e0e8fc-2d41-470f-b743-e84ffe9204ba#-the-golden-formula)
2. [Core Techniques (8)](https://claude.ai/chat/63e0e8fc-2d41-470f-b743-e84ffe9204ba#-core-techniques)
3. [Universal Master Template](https://claude.ai/chat/63e0e8fc-2d41-470f-b743-e84ffe9204ba#-universal-master-template)
4. [Templates by Task Type (12)](https://claude.ai/chat/63e0e8fc-2d41-470f-b743-e84ffe9204ba#-templates-by-task-type)
5. [Templates by Domain / Use-Case (10)](https://claude.ai/chat/63e0e8fc-2d41-470f-b743-e84ffe9204ba#-templates-by-domain--use-case)
6. [XML Tag Patterns (Anthropic)](https://claude.ai/chat/63e0e8fc-2d41-470f-b743-e84ffe9204ba#-xml-tag-patterns-anthropic-recommended)
7. [Quick Modifier Phrases](https://claude.ai/chat/63e0e8fc-2d41-470f-b743-e84ffe9204ba#-quick-modifier-phrases)
8. [Skills & Competency Map](https://claude.ai/chat/63e0e8fc-2d41-470f-b743-e84ffe9204ba#-skills--competency-map)
9. [Do's vs Don'ts](https://claude.ai/chat/63e0e8fc-2d41-470f-b743-e84ffe9204ba#-dos-vs-donts)
10. [Anti-Patterns to Avoid](https://claude.ai/chat/63e0e8fc-2d41-470f-b743-e84ffe9204ba#-anti-patterns-to-avoid)
11. [Curated Resources Library](https://claude.ai/chat/63e0e8fc-2d41-470f-b743-e84ffe9204ba#-curated-resources-library)

---

## ✨ The Golden Formula

```
Perfect Prompt = Context + Task + Constraints + Output Format
```

|Part|What to Include|
|---|---|
|🧠 **Context**|Project type, stack, language version, existing code|
|🎯 **Task**|One clear sentence — what to build / fix / refactor|
|🔒 **Constraints**|Libraries to avoid, line limits, patterns to follow|
|📦 **Output Format**|Code only / with tests / with explanation / diff only|

---

## 🧠 Core Techniques

### 1. 🎭 Role Priming

Assign a specific expert persona to shift reasoning mode. Use the system prompt for role, user turn for task.

```
You are a senior [backend / frontend / fullstack / DevOps] engineer
specializing in [distributed systems / React performance / database optimization].

[Your task here]
```

**Role Variants Library:**

- `"You are a senior security engineer. Audit this code for vulnerabilities."`
- `"You are a TypeScript expert. Refactor this JS to fully typed TS."`
- `"You are a database architect. Optimize these queries for a 10M-row table."`
- `"You are a code reviewer at Google. Review this PR with high standards."`
- `"You are a TDD practitioner. Write tests first, then implementation."`
- `"You are a performance engineer. Analyze and optimize this function."`

---

### 2. 🪜 Chain-of-Thought (CoT)

Force step-by-step reasoning BEFORE writing code. Prevents shallow, incorrect solutions.

**Standard CoT:**

```
Before writing any code, think through:
1. What are the edge cases?
2. What is the data flow?
3. What can go wrong?
Then write the implementation.
```

**XML CoT (Anthropic-Recommended):**

```xml
<thinking>
Analyze: edge cases, data flow, error conditions, performance implications
</thinking>

<answer>
[Final implementation here]
</answer>
```

**For Claude 4+ Reasoning Models:** Use general high-level instructions — let the model think autonomously.

```
Think deeply about this problem before responding.
Consider the full implications of your approach.
```

---

### 3. 🔬 Few-Shot / Multishot Examples

Show 2–3 examples of the exact pattern you want. The model mirrors your style instantly.

```xml
<examples>
  <example>
    Input:  getUserById(id)
    Output: async (id: string): Promise<User | null> => {
              try { return await db.user.findUnique({ where: { id } }) }
              catch (e) { logger.error(e); return null; }
            }
  </example>
  <example>
    Input:  getOrderById(id)
    Output: async (id: string): Promise<Order | null> => {
              try { return await db.order.findUnique({ where: { id } }) }
              catch (e) { logger.error(e); return null; }
            }
  </example>
</examples>

Now write getProductById(id) following the exact same pattern.
```

---

### 4. ⛓️ Prompt Chaining

Break large tasks into focused sub-prompts. Each output feeds the next.

```
Chain pattern:
Prompt 1 → Generate   "Write the function with unit tests"
Prompt 2 → Review     "Review the above for bugs. Score A–F and list issues."
Prompt 3 → Improve    "Fix the issues identified in the review."
Prompt 4 → Finalize   "Add JSDoc, TypeScript types, and cleanup."
```

**Common chains:**

- `Research → Outline → Draft → Edit → Format`
- `Generate → Review → Improve` (self-correction loop)
- `Scaffold → Implement → Test → Document`
- `Plan → Build → Optimize → Harden`

> 💡 Run independent steps in **parallel**. Only chain sequentially when outputs depend on previous steps.

---

### 5. ❓ Anticipate-and-Ask (Meta Prompting)

Tell the model to ask clarifying questions BEFORE starting. Eliminates wrong assumptions.

```
Before writing any code, list every clarifying question that would
change your implementation. Ask them all at once.
I will answer, then you proceed.
```

---

### 6. 📌 Scope Isolation

One function / one file at a time. Bigger scope = more hallucinations.

```
Only modify the validateEmail() function.
Do not touch any other functions in this file.
Do not add features beyond what I asked.
Do not refactor surrounding code.
```

> From Anthropic Claude 4 best practices: _"Avoid over-engineering. Only make changes directly requested or clearly necessary."_

---

### 7. 🔁 Iterative Steer — Not Restart

When output is 70% right, steer with a targeted follow-up. Never delete and re-prompt from scratch.

```
Good. Now:
1. Add TypeScript generics to the return type
2. Replace callbacks with async/await
3. Add Zod validation on the input
Keep everything else exactly the same.
```

---

### 8. 💾 Codebase Style Priming

Start sessions by pasting your ESLint config, a sample component, or style guide. Calibrates all subsequent outputs.

```xml
<style_guide>
[paste your eslint.config.js or .prettierrc]
[paste one well-written component as the reference example]
</style_guide>

All code you generate in this conversation must match this style exactly.
```

---

## 📋 Universal Master Template

```xml
<role>
You are a senior [frontend / backend / fullstack] engineer
expert in [stack: e.g., Next.js 14, TypeScript, Prisma, Postgres].
</role>

<context>
Project: [SaaS dashboard / REST API / CLI tool / mobile app]
Stack:   [e.g., Next.js 14, TypeScript, Prisma, PostgreSQL, Redis]
Module:  [path/to/file.ts — or paste the relevant existing code]
</context>

<task>
[One clear sentence: what to build / fix / refactor]
</task>

<requirements>
- [Must-have 1]
- [Must-have 2]
- [Nice-to-have — label it clearly]
</requirements>

<constraints>
- DO NOT use [library / pattern to avoid]
- Must be compatible with [Node 20 / React 18 / Python 3.12]
- Max complexity: [simple and readable / production-grade]
- No new external dependencies
</constraints>

<output_format>
Return:  [full file / changed functions only / diff only]
Include: [unit tests / JSDoc / TypeScript types / inline comments]
Style:   [ESLint Airbnb / Prettier / team conventions]
</output_format>
```

---

## 📁 Templates by Task Type

### 🐛 Bug Fix

```xml
<bug>
Error:   [exact error message + full stack trace]
File:    [src/path/to/file.ts]
Line:    [42]
Trigger: [what action or input causes it]
Context: [what was working before, recent changes]
</bug>

<code>
[paste the broken function / component here]
</code>

Before fixing, explain in 2 sentences WHY this breaks.
Then provide the minimal fix. Do NOT change the function signature.
Do NOT refactor surrounding code.
```

---

### ♻️ Refactor

```xml
<code_to_refactor>
[paste code here]
</code_to_refactor>

<goals>
- Improve: [readability / performance / testability / maintainability]
- Apply pattern: [hooks / composition / SOLID / functional]
- Target audience: [junior devs will read this]
</goals>

Rules:
- SAME external interface (props / signature / exports)
- NO behavior changes whatsoever
- NO new dependencies
- Show a brief diff summary at the end
```

---

### ✨ New Feature

```xml
<context>
Stack:           [Next.js / React / Vue / Svelte]
Design system:   [Tailwind / MUI / shadcn/ui]
Existing pattern: [paste similar component for reference]
</context>

<task>
Build: [feature name and what it does]
</task>

Think step by step:
1. List all edge cases
2. Describe data flow
3. Then write the code

Include all states:
- Default / Hover / Active / Disabled
- Loading skeleton
- Empty state
- Error state
- Accessibility: ARIA labels, keyboard navigation
```

---

### 🔍 Code Review

```xml
<code>
[paste code here]
</code>

Review and categorize every issue found:
🔴 CRITICAL — security hole, data loss risk, crash
🟡 WARNING  — performance issue, bad pattern, tech debt
🟢 STYLE    — naming, readability, minor improvements

For each issue:
- Line number
- Explain why it's a problem
- Provide the exact fix

Focus areas: [security / performance / maintainability / all]
```

---

### 🧪 TDD (Test-First)

```
Function to implement: [name + what it does in plain English]
Framework: [Vitest / Jest / Mocha / Pytest]
Language:  [TypeScript / JavaScript / Python]

Step 1: Write tests covering:
  - Happy path (expected usage)
  - Empty / null / undefined inputs
  - Edge cases: [list specific ones e.g. empty array, duplicate keys]
  - Error / exception conditions
  - Performance: [e.g., handles 10k rows without timeout]

Step 2: Write the implementation that passes ALL tests.

No external dependencies beyond: [allowed libraries]
```

---

### 📚 Documentation Generator

```xml
<code>
[paste module / file / class]
</code>

Generate JSDoc for every exported symbol:
- @param     — name, type, description, whether optional
- @returns   — type and what it represents
- @throws    — error type and when it's thrown
- @example   — realistic usage with real-looking data
- @since     — [version number]

Audience: mid-level developer, not a beginner.
DO NOT document private or internal helpers.
Keep descriptions concise and actionable.
```

---

### 🏗️ Feature Scaffolding

```
Build: [feature / module / service name]
Stack: [your stack]
Pattern: [REST API / GraphQL / Event-driven / MVC]

Instructions:
1. Show the complete file/folder tree FIRST
2. Wait for my "next" before implementing each file
3. Implement one file at a time, fully
4. Flag every assumption you make with ⚠️
5. Show which file you're on: "File 2 of 7"

Start with: folder structure only.
```

---

### 🔀 Code Migration

```xml
<old_code>
[paste old code]
</old_code>

Migrate from: [v1 / Class components / CommonJS / Python 2]
Migrate to:   [v2 / Hooks + functional / ESM / Python 3.12]

Rules:
- Preserve ALL existing behavior — no silent changes
- Flag breaking changes with ⚠️ and explain each one
- Show a diff summary at the end
- Mark deprecated API usages you replaced
- Do not add new features during migration
```

---

### 🔌 API Integration

```xml
<api_spec>
Name:     [API name e.g. Stripe, SendGrid, GitHub]
Endpoint: [POST https://api.example.com/v1/resource]
Auth:     [Bearer token / API key in header / OAuth 2.0]
Request:  [paste example request body]
Response: [paste example response JSON]
</api_spec>

Build a typed integration module that includes:
- TypeScript types for request and response
- Retry logic (3 retries, exponential backoff)
- Timeout handling (5 second default)
- Proper error types (network error vs API error vs validation error)
- Loading / success / error states for UI consumption
- Unit test with mocked HTTP responses
```

---

### 🛡️ Security Audit

```xml
<code>
[paste code]
</code>

Audit for security vulnerabilities. For each finding:
- Vulnerability type
- Severity: Critical / High / Medium / Low
- CVE reference if applicable
- Exact line(s) affected
- Explanation of exploit scenario
- Concrete fix with code

Check for:
- SQL / NoSQL injection
- XSS / CSRF exposure
- Exposed secrets or hardcoded credentials
- Insecure deserialization
- Missing authentication / authorization checks
- Improper error messages leaking internals
- Dependency vulnerabilities
```

---

### ⚡ Performance Optimization

```xml
<code>
[paste function / query / component]
</code>

<context>
Scale: [e.g., 100k requests/day, 10M DB rows, 50 concurrent users]
Current bottleneck: [describe the symptom — slow query, high memory, etc.]
</context>

Analyze for:
- Time complexity (Big O) — current and proposed
- Unnecessary re-renders or re-computations
- N+1 query problems
- Missing DB indexes
- Caching opportunities
- Memory leaks

Show: before vs after with estimated improvement percentage.
```

---

### 🗄️ Database & Query

```xml
<schema>
users(id UUID, email TEXT, role TEXT, created_at TIMESTAMPTZ)
posts(id UUID, user_id UUID, title TEXT, status TEXT, published_at TIMESTAMPTZ)
comments(id UUID, post_id UUID, user_id UUID, body TEXT, created_at TIMESTAMPTZ)
</schema>

ORM / Query Language: [Prisma / Drizzle / TypeORM / raw SQL / SQLAlchemy]
Database: [PostgreSQL 16 / MySQL 8 / SQLite]

Write a query / resolver to: [describe exactly what you need]

Include:
- Pagination (cursor-based preferred over offset)
- Proper indexes suggestion
- N+1 prevention (use includes / joins)
- Type-safe return shape
```

---

### 🚀 CI/CD Pipeline

```
Generate a [GitHub Actions / GitLab CI / CircleCI] pipeline for:

Project: [monorepo / single app]
Stack:   [Node.js 20 / Python 3.12 / Docker + Kubernetes]

Pipeline stages:
1. Lint + type check (fail fast)
2. Unit tests + integration tests with coverage report
3. Security scan (e.g., npm audit / Snyk)
4. Build + Docker image push to [ECR / GCR / Docker Hub]
5. Deploy to [staging → production with manual approval gate]
6. Notify [Slack / email] on failure with context

Optimizations:
- Cache: node_modules / pip / Docker layers
- Run independent jobs in parallel
- Skip deploy if only docs changed
```

---

## 🎯 Templates by Domain / Use-Case

### 🧩 Apply a Design Pattern

```xml
<code>
[paste messy or unstructured code]
</code>

Apply the [Repository / Factory / Observer / Strategy / Decorator /
Command / Facade / Builder] pattern.

Provide:
1. Why this pattern fits (2–3 sentences)
2. Before vs after comparison
3. The refactored implementation
4. Keep the public interface identical — no breaking changes
```

---

### 📊 Data Transformation

```xml
<input_sample>
[paste sample input: JSON / CSV / array / object]
</input_sample>

<desired_output>
[paste the exact output shape you want]
</desired_output>

Language: [TypeScript / Python / SQL / JavaScript]
Scale:    [one-time script / production pipeline / streaming]

Handle gracefully:
- Null / undefined / missing keys
- Type coercion and mismatches
- Malformed records (skip or throw?)

Include a test using the exact sample data above.
```

---

### 🎨 UI Component

```
Build: [ComponentName]
Framework:    [React 18 / Vue 3 / Svelte 5]
Styling:      [Tailwind CSS / CSS Modules / styled-components]
Design ref:   [describe layout or paste Figma spec]

Props API:
  - [propName]: [type] — [description]
  - [propName]: [type] — [description]

States to implement:
  - Default
  - Hover / Focus / Active
  - Disabled
  - Loading (skeleton)
  - Empty state
  - Error state

Accessibility:
  - ARIA roles and labels
  - Keyboard navigation (Tab, Enter, Escape)
  - Screen reader friendly

Include: Storybook story or basic usage example
```

---

### 🔧 CLI Tool

```
Build a CLI tool in [Node.js / Python / Go / Rust]:

Name: [tool-name]
Purpose: [what it does in one sentence]

Commands:
  [tool-name] init    — [what init does]
  [tool-name] run     — [what run does]
  [tool-name] --help  — auto-generated help text

Features:
- Argument parsing with validation
- Config file support (.toolrc or tool.config.js)
- Colored output (errors in red, success in green)
- Progress indicator for long operations
- Graceful error messages (no stack traces to end user)
```

---

### 🤖 AI / LLM Feature Integration

```xml
<context>
Framework: [LangChain / LlamaIndex / raw API / Vercel AI SDK]
Model:     [claude-sonnet-4-6 / gpt-4o / gemini-1.5-pro]
Use case:  [RAG / chatbot / code generation / summarization]
</context>

Build: [feature description]

Include:
- Prompt template with variable slots
- Streaming response handling
- Token usage tracking
- Error handling for rate limits and timeouts
- TypeScript types for request/response
- Cost estimation comment

Do NOT: hardcode API keys, ignore streaming errors, skip retries
```

---

### 📱 React Native / Mobile

```
Build: [screen / component / feature]
Framework: [React Native / Expo SDK 51]
Navigation: [React Navigation v6 / Expo Router]

Platform targets: [iOS / Android / both]

Include:
- Platform-specific styles (iOS shadow vs Android elevation)
- Safe area handling
- Keyboard avoiding behavior
- Loading / error / empty states
- Accessibility: accessibilityLabel, accessibilityRole
- Performance: FlatList over ScrollView for long lists
```

---

### 🧱 Monorepo / Architecture

```
I'm building a [monorepo / microservices / modular monolith]:

Scale: [team size, number of services/apps, expected traffic]
Stack: [Turborepo / Nx / pnpm workspaces + your tech]

Design:
1. Recommend a folder/package structure
2. Explain shared package strategy (ui, utils, types, config)
3. Show example files for: routes, services, controllers, tests
4. CI/CD strategy for monorepo (affected builds only)
5. Dependency rules (what can import what)

Show concrete file examples, not just theory.
```

---

## 🏷️ XML Tag Patterns (Anthropic-Recommended)

> Claude was specifically trained to recognize XML structure. Using XML tags improves accuracy, reduces misinterpretation, and enables programmatic output parsing.

### Standard Structure Tags

```xml
<role>Senior engineer persona</role>
<context>Project info, stack, file paths</context>
<instructions>Step-by-step task description</instructions>
<data>Input data / code to work on</data>
<constraints>What NOT to do</constraints>
<output_format>Expected shape and style</output_format>
```

### Chain-of-Thought Tags

```xml
<thinking>
  Internal reasoning: edge cases, data flow, risks, tradeoffs
</thinking>

<answer>
  Final code output
</answer>
```

### Few-Shot Example Tags

```xml
<examples>
  <example>
    <input>getUserById(id)</input>
    <output>[your pattern implementation]</output>
  </example>
  <example>
    <input>getOrderById(id)</input>
    <output>[same pattern, different entity]</output>
  </example>
</examples>
```

### Output Control Tags

```xml
<output>
  <code>implementation here</code>
  <tests>test file here</tests>
  <explanation>plain English summary</explanation>
  <warnings>things to watch out for</warnings>
  <diff>what changed from original</diff>
</output>
```

### Multi-File Context Tags

```xml
<file path="src/hooks/useAuth.ts">
  [paste file content]
</file>

<file path="src/api/auth.ts">
  [paste file content]
</file>

Now add refresh token logic to useAuth.ts
that calls the /api/refresh endpoint in auth.ts.
```

### Bug Report Tags

```xml
<bug_report>
  <error>exact error message</error>
  <stack_trace>full stack trace</stack_trace>
  <reproduction>steps to reproduce</reproduction>
  <code>broken function</code>
  <expected>what should happen</expected>
  <actual>what actually happens</actual>
</bug_report>
```

### ⚡ Power Combo — XML + CoT + Few-Shot

```xml
<role>Senior TypeScript engineer</role>

<examples>
  <example>[your reference pattern]</example>
</examples>

<thinking>
  Analyze edge cases and data flow before coding
</thinking>

<task>
  Build [feature] following the pattern in examples
</task>

<output>
  code + tests + warnings
</output>
```

---

## 🎛️ Quick Modifier Phrases

Append any of these to sharpen any prompt:

### 🧠 Reasoning Modifiers

- `"Think step by step before writing any code"`
- `"Explain your approach in 2 sentences before starting"`
- `"What are the 3 most likely failure modes here?"`
- `"List all edge cases before implementing"`
- `"What would you do differently if this needed to scale 100x?"`

### 📦 Output Modifiers

- `"Return changed functions only, not the full file"`
- `"Show a unified diff, not the full rewrite"`
- `"Code only — no explanation unless I ask"`
- `"Include inline comments only where logic isn't obvious"`
- `"Add TypeScript types for every parameter and return value"`
- `"Include a usage example at the bottom"`

### 🔒 Constraint Modifiers

- `"No external dependencies beyond [X]"`
- `"Production-ready only — no TODO comments"`
- `"Do not over-engineer — minimum complexity for the task"`
- `"Do not refactor code I didn't ask you to touch"`
- `"Must work in Node 18 and browser environments"`

### ✅ Quality Modifiers

- `"Include error handling for every external call"`
- `"Add input validation at system boundaries"`
- `"Write tests for every exported function"`
- `"Flag anything you're uncertain about with ⚠️"`
- `"Point out security implications if any"`
- `"Note any performance concerns"`

### 🔄 Iteration Modifiers

- `"Give me 3 alternative approaches, ranked by tradeoff"`
- `"What would the simplest possible version look like?"`
- `"How would a senior engineer at Google approach this differently?"`
- `"What's missing from this implementation?"`

---

## 💡 Skills & Competency Map

### 🟣 Prompt Writing Skills

- [ ] Write specific, not vague — include stack, version, file name
- [ ] One task per prompt — never ask for 3 features at once
- [ ] State the WHY, not just the WHAT
- [ ] Use positive framing ("do X") not just negative ("don't do Y")
- [ ] Define output format every time
- [ ] Use XML tag structure for complex prompts

### 🔵 Context Engineering Skills

- [ ] Inject multi-file context with `<file path="...">` tags
- [ ] Always include schema / DB structure for data tasks
- [ ] Paste exact error message + stack trace for bug fixes
- [ ] Prime with ESLint config or sample component for style calibration
- [ ] Place long context at TOP of prompt (before instructions)
- [ ] Be aware of token budget — don't paste entire codebases

### 🟢 Iteration & Validation Skills

- [ ] Build and maintain a personal prompt library
- [ ] Version prompts in git like code
- [ ] Test prompts with multiple inputs before relying on them
- [ ] Steer with follow-ups — don't restart from scratch
- [ ] Always verify library API references (hallucination risk)
- [ ] Verify security-sensitive output manually

### 🟡 Advanced Skills

- [ ] Prompt chaining for multi-step workflows
- [ ] Self-correction loops (generate → review → improve)
- [ ] Parallel prompting for independent subtasks
- [ ] Evals and regression tests for production prompts
- [ ] CI/CD prompt validation pipelines

### 📈 Prompt Maturity Levels

|Level|Name|Description|
|---|---|---|
|1|Beginner|Single-line requests, no context, high frustration|
|2|Intermediate|Adds role + stack + task, uses follow-ups, saves good prompts|
|3|Advanced|XML tags, CoT, few-shot, 20+ template library, chaining|
|4|Expert|Context engineering, evals, parallel tools, CI prompt testing|
|5|Master|Builds prompt systems, teaches teams, ships AI-native products|

---

## ⚖️ Do's vs Don'ts

|Scenario|❌ Weak Prompt|✅ Power Prompt|
|---|---|---|
|**Feature**|"Make a login form"|"Build a React login form with email/password, Zod validation, error states, Tailwind styling. No external auth libs."|
|**Bug Fix**|"Fix this code"|"This async function throws 'Cannot read property of undefined' when API returns empty array. Fix it, add null-guard, don't change the interface."|
|**Refactor**|"Make this cleaner"|"Refactor this class to functional components with hooks. Same props API. Add JSDoc. No behavior changes."|
|**New File**|"Write a utility"|"Write a TypeScript date-formatting utility using date-fns. Named exports only. Include Vitest unit tests."|
|**Architecture**|"How should I structure this?"|"Node.js REST API, 50+ endpoints, PostgreSQL + Prisma. Suggest folder structure for scale. Show example files for routes, services, controllers."|
|**Database**|"Write a query"|"Prisma + PostgreSQL. Schema: [paste it]. Get all posts with author email. Include pagination, prevent N+1."|
|**Debugging**|"Why doesn't this work?"|"Exact error: [paste]. Stack trace: [paste]. Function: [paste]. Expected: X. Actual: Y. Explain root cause first, then fix."|

---

## 🚫 Anti-Patterns to Avoid

### ❌ The Vague Mega-Request

```
Bad:  "Build me a full authentication system"
Good: "Build the JWT token validation middleware for Express.
       Verify RS256 signature, extract user claims,
       attach to req.user, return 401 with message on failure."
```

### ❌ No Context Injection

```
Bad:  "Fix the bug in my auth hook"
Good: "Fix the bug in useAuth.ts [paste file].
       Error: 'Cannot read properties of null (reading token)' at line 23.
       Happens when user refreshes the page while logged in."
```

### ❌ Expecting Perfection in One Shot

```
Bad:  [Reprompt from scratch when output is 80% right]
Good: "Good start. Now: add error handling to the catch block,
       change the return type to Promise<Result<T, Error>>,
       and remove the console.log statements."
```

### ❌ Scope Creep in Prompt

```
Bad:  "Refactor this + add tests + optimize performance + update docs"
Good: One prompt per concern. Chain them sequentially.
```

### ❌ Trusting Without Verifying

```
Risk areas to always verify manually:
- Library API method signatures (hallucination hot zone)
- Security-sensitive implementations
- Database query performance at scale
- Regex patterns (especially complex ones)
- Cryptographic implementations
```

### ❌ No Output Format = Inconsistent Results

```
Bad:  [no output specification]
Good: "Return: the modified function only (not the full file).
       Include: JSDoc comment above it.
       Do not include any explanation — code only."
```

---

## 🌐 Curated Resources Library

### 📖 Official Documentation

|Resource|URL|What's Inside|
|---|---|---|
|**Anthropic Prompt Engineering**|[docs.anthropic.com](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)|XML tags, CoT, role prompts, multishot, chaining|
|**Claude 4 Best Practices**|[docs.anthropic.com](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices)|Parallel tools, adaptive thinking, vision, coding tips|
|**Anthropic Prompt Improver**|[console.anthropic.com](https://console.anthropic.com/)|Auto-enhances prompts: XML, CoT, examples|
|**OpenAI Prompt Engineering**|[platform.openai.com](https://platform.openai.com/docs/guides/prompt-engineering)|Frontend cookbook, agentic workflows, GPT-5 tips|
|**OpenAI Cookbook**|[cookbook.openai.com](https://cookbook.openai.com/)|RAG, function calling, evals, agent recipes|
|**Google Gemini Prompting**|[ai.google.dev](https://ai.google.dev/gemini-api/docs/prompting-strategies)|Multimodal, Vertex AI, few-shot strategies|
|**Google Prompt Engineering PDF**|[cloud.google.com](https://cloud.google.com/)|68-page internal-style best practices guide|
|**Microsoft Azure Prompt Guide**|[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/ai-studio/)|Tool calling, function design, prompt chaining|

---

### ⭐ GitHub Repositories

|Repo|Stars|What's Inside|
|---|---|---|
|[Awesome-Prompt-Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering)|15k+ ⭐|Curated megalist: all models, MCP, tools, papers|
|[claude-prompt-engineering-guide](https://github.com/ThamJiaHe/claude-prompt-engineering-guide)|Growing|Anthropic 10-component framework, real-world patterns|
|[awesome-chatgpt-prompts](https://github.com/f/awesome-chatgpt-prompts)|100k+ ⭐|Community prompts, role personas, use-cases|
|[fabric](https://github.com/danielmiessler/fabric)|25k+ ⭐|CLI prompt framework, 100+ patterns for tasks|
|[system-prompts-and-models](https://github.com/elder-plinius/L1B3RT4S)|5k+ ⭐|Leaked/published system prompts from major AI tools|
|[LangChain](https://github.com/langchain-ai/langchain)|90k+ ⭐|Prompt chaining, RAG, agents, tool use|
|[PromptFlow](https://github.com/microsoft/promptflow)|10k+ ⭐|Microsoft's prompt testing + CI/CD framework|

---

### 🛠️ Tools & Platforms

|Tool|Best For|Free?|
|---|---|---|
|**Anthropic Workbench**|Claude prompt testing + improvement|Yes (API key)|
|**Lilypad (Mirascope)**|Prompt versioning, logging, evals|Open source|
|**PromptPerfect**|Auto-optimize prompts for any model|Freemium|
|**LangChain**|Chaining, RAG, agents|Open source|
|**Poe (Quora)**|Test across 100+ models at once|Freemium|
|**PromptBuilder.cc**|Generators for Claude/GPT/Gemini|Free|
|**Promptmetheus**|Prompt management for teams|Paid|
|**Helicone**|LLM observability + prompt logging|Freemium|

---

### 📚 Deep Reads & Research

|Resource|Source|Key Insight|
|---|---|---|
|[Prompt Templates Over Prompt Engineering](https://mitsloan.mit.edu/ideas-made-to-matter/prompt-engineering-so-2024-try-these-prompt-templates-instead)|MIT Sloan|Reusable template libraries beat one-off prompts|
|[Context Engineering for Agents](https://docs.anthropic.com/)|Anthropic|Evolution beyond prompts: state, memory, tools, MCP|
|[Complete PE Guide 2025](https://www.aiwithgrant.com/guides/anthropic-prompt-engineering-overview)|aiwithgrant|All Anthropic techniques in one progressive guide|
|[Prompt Engineering in 2025](https://www.news.aakashg.com/p/prompt-engineering)|Aakash Gupta|Research-backed techniques from $50M ARR AI companies|
|[8 Best PE Tools](https://mirascope.com/blog/prompt-engineering-tools)|Mirascope|Tool comparison: Lilypad, LangChain, PromptPerfect|

---

### 🔗 Claude-Specific Resources

|Resource|Description|
|---|---|
|[Anthropic Prompt Library](https://docs.anthropic.com/en/prompt-library)|Official curated examples for various tasks|
|[Claude's Extended Thinking Tips](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/extended-thinking-tips)|How to prompt Claude's reasoning mode|
|[Chain Complex Prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-prompts)|Official guide on multi-step prompt chaining|
|[Reduce Hallucinations](https://docs.anthropic.com/en/docs/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)|Techniques to improve factual accuracy|
|[Claude Code](https://claude.ai/code)|Claude's agentic CLI coding tool|

---

## ⚡ The 30-Second Cheatsheet

```
Before every prompt, check:
✓ Stack + language version included?
✓ Existing code or schema pasted?
✓ Single clear objective?
✓ Constraints stated (no X, compatible with Y)?
✓ Output format specified?
✓ Edge cases mentioned?
✓ Error message included (if debugging)?

Power moves:
→ Use XML tags for any complex prompt
→ Add <thinking> before <answer> for hard problems
→ Paste 2 examples in <examples> for pattern matching
→ Say "ask me clarifying questions first" for big tasks
→ Chain prompts: Generate → Review → Improve
→ Steer with follow-ups, don't restart from scratch
→ Save every great prompt to your personal library
```

---

_⚡ Built from: Anthropic Docs · OpenAI · MIT Sloan Research · GitHub Community · Claude 4 Best Practices_  
_📅 Last updated: February 2026_