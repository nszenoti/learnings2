
# Universal Cursor/Copilot Effectiveness Guide

Forget Flutter—these principles apply to **any language, any framework**.

---

## **The "3C" Prompting Framework**

Every good prompt has three elements:

### **1. CONTEXT (Where)**
```
❌ "Fix this function"
✅ "Fix the `calculateTotal` function in @lib/services/cart.dart
   It's throwing null errors on line 42 when `items` array is empty"
```

**Context Tools:**
- `@file.dart` / `#file:path` - Reference specific files
- `@codebase` / `#codebase` - Reference entire project
- `@terminal` / `#terminal` - Reference command output
- `@git` - Reference recent changes

---

### **2. CONSTRAINTS (Rules)**
```
❌ "Create API client"
✅ "Create API client that:
   - Uses Axios with timeout of 5000ms
   - Intercepts 401 errors and calls @lib/auth/refresh.ts
   - Returns Either<Error, T> (never throw exceptions)
   - Matches existing pattern in @lib/services/user-api.ts
   - Include error logging with winston"
```

**Key Constraints to Always Include:**
- Error handling pattern
- State management approach
- Styling/theming system
- Testing requirements
- Performance limits (no DB calls in build methods, etc.)

---

### **3. CLEAR OUTCOME (What Success Looks Like)**
```
❌ "Improve performance"
✅ "Improve performance so the list renders in <16ms for 1000 items.
   Current implementation is @lib/components/List.tsx lines 15-30.
   Use virtual scrolling. Run lighthouse and confirm score >90."
```

---

## **The "Goldilocks" Task Size Rule**

| Task Size | Too Small | Just Right | Too Big |
|-----------|-----------|------------|---------|
| **Lines of Code** | >10 | 10-100 | <100 |
| **Files Changed** | 1 | 2-5 | >5 |
| **Time to Review** | <2 min | 5-10 min | >15 min |

**Rule:** If a task takes you >15 mins to review, it's too big. Split it.

---

## **The "Prompt Pyramid" (Start Wide, Go Deep)**

### **Tier 1: One-Shot (80% of tasks)**
```
"Create a Button component in @components/Button.tsx
- Accepts variant: 'primary' | 'secondary' | 'ghost'
- Accepts size: 'sm' | 'md' | 'lg'
- Uses our Tailwind config from @utils/tailwind.ts
- Forward refs
- 30 lines max"
```

### **Tier 2: Two-Stage (15% of tasks)**
```
Stage 1: "What are 3 ways to implement caching for this API client?"  
Stage 2: "Implement option #2 using Redis from @lib/cache/redis.ts"
```

### **Tier 3: Multi-Step (5% of tasks—Use Agent)**
```
"1. Analyze @lib/services/payment.ts for race conditions
 2. Propose fix strategy
  3. Implement with tests
  4. Run existing test suite
  5. Generate performance comparison"
```

---

## **The "Trust Ladder" Workflow**

Don't let AI touch critical code until you've built trust:

**Week 1:** Tests, docs, logging, simple utilities  
**Week 2:** Refactors, bug fixes in non-core modules  
**Week 3:** New features in isolated areas  
**Week 4+:** Core business logic (with human review)

**Always:** Review diff line-by-line. AI is a junior dev on steroids.

---

## **The "Cost Firewall" (Cursor-Specific)**

### **When to Use Each Model:**

**Auto Model (Unlimited):**
- Autocomplete
- Simple chat questions
- Small refactors (<20 lines)

**Claude Sonnet/GPT-4 (Premium):**
- Complex debugging
- Multi-file refactors
- Architectural decisions

**Claude Opus (Ultra-Premium):**
- Debugging production issues
- Performance optimization
- Security-sensitive code

**Max Mode (Expensive):**
- Debugging mysterious errors
- Understanding large legacy codebases
- Use <5 times/day

**Rule:** Start in Auto. Only escalate if AI is confused.

---

## **The "Rubber Duck Protocol"**

Before asking AI for a solution, explain the problem to it:

```
"I'm seeing a race condition where user data is null when the dashboard loads.
Here's the flow:
1. App starts → fetchUser() in @app/init.ts
2. Dashboard mounts immediately 
3. userStore is accessed before fetch completes

I think the issue is..."

[Let AI respond, often you'll solve it yourself]

"Actually, never mind—I see the problem. But let's fix it by adding a loading state.
Generate the fix in @stores/user.ts and @pages/Dashboard.tsx"
```

**Why:** Forces you to articulate the problem clearly + AI catches what you miss.

---

## **The "3-Message Limit"**

If you need 3+ follow-up prompts, **start a new chat**.

**Old chat history confuses the AI** with stale context.

---

## **The "Pattern Reference" Trick**

Never make AI guess your patterns. Point to existing code:

```
❌ "Create a new API service like the others"
✅ "Create a new API service following the EXACT pattern in 
   @lib/services/user-api.ts:
   - Same error handling
   - Same interceptor pattern  
   - Same Either<L,R> return type
   - Same logging format"
```

---

## **The "Test-First" Reverse Prompt**

For critical code, make AI write tests **before** implementation:

```
"Write tests for a function that:
- Calculates fibonacci sequence recursively
- Handles n up to 1000 without stack overflow
- Returns Either<InvalidInputError, BigInt>

Then implement the function to make tests pass.

Run tests after each iteration: `npm test fibonacci.test.ts`"
```

**Benefit:** AI thinks through edge cases first.

---

## **The "YOLO Mode Safety Net" (Cursor)**

When using Agent/YOLO mode that runs commands:

```
"Implement the feature and run:
1. `npm run lint` — fix all auto-fixable issues
2. `npm test` — ensure no regressions
3. `npm run build` — verify production build works

If any step fails, stop and show me the error.
Do not proceed to next step until current step passes."
```

**This prevents cascading failures.**

---

## **The "Documentation Debt" Killer**

After AI writes code, immediately ask:

```
"Generate JSDoc/TSDoc for the functions you just created.
Include:
- @param types and descriptions
- @return type and description
- @throws for all error cases
- @example with realistic usage

Add to @lib/utils/new-feature.ts lines 1-50"
```

**Do this while code is fresh in AI's context.**

---

## **The "Skills.md" Lifecycle**

Your `.cursor/skills.md` should evolve:

**Day 1:** Basic project structure  
**Week 1:** Add "Common Mistakes We Made" section  
**Week 2:** Add "Performance Rules" (no DB in loops, etc.)  
**Month 1:** Add "Security Checklist" (sanitize inputs, etc.)

**Review it monthly.** Delete outdated rules.

---

## **Common Pitfalls to Avoid**

### **❌ The "Write My App" Trap**
```
"Build me a full-stack SaaS app"
→ AI will create garbage. Too big, too vague.
```

**✅ Fix:** Break into 20 separate prompts, one per feature.

---

### **❌ The "No Context" Trap**
```
"Fix the bug"
→ AI has no idea which bug.
```

**✅ Fix:** Always include error messages, stack traces, and file references.

---

### **❌ The "Accept Everything" Trap**
- Never accept agent changes without reviewing each file
- Never accept code you don't understand
- Never ship AI code without running tests

---

### **❌ The "Chat Forever" Trap**
- 10+ message thread = start fresh
- Old context = hallucinations and contradictions

---

## **The "Prompt Arsenal" (Keep These Handy)**

### **For Debugging:**
```
"Explain this error in @terminal output:
- Root cause
- Which file is responsible
- 3 possible fixes
- Which fix is safest"
```

### **For Refactoring:**
```
"Refactor @lib/old-code.ts to:
- Reduce from 200 to <100 lines
- Extract 3 pure functions
- No functional changes
- Match test coverage"
```

### **For Review:**
```
"Review @lib/new-feature.ts for:
- Security vulnerabilities (SQL injection, XSS)
- Performance issues (N+1 queries, memory leaks)
- Code style violations
- Missing error handling"
```

### **For Learning:**
```
"Explain the pattern in @lib/utils/hooks/useAuth.ts
like I'm a junior dev:
- What problem does it solve?
- How does it work step-by-step?
- When should I NOT use it?
- Show 2 usage examples"
```

---

## **The "5-Minute Rule"**

**If AI takes >5 mins to generate, your prompt is too big or vague.**

**Abort, restructure, retry.**

---

## **The "Human-AI Contract"**

You are the **senior developer**. AI is the **intern**.

**Your job:** Architecture, critical decisions, code review, testing strategy  
**AI's job:** Boilerplate, pattern implementation, debugging assistance, documentation

**Never abdicate responsibility.** AI accelerates, it doesn't replace.

---

## **Quick Reference: Prompt Templates**

| Goal | Template |
|------|----------|
| **Create component** | "Create [component] in @path with [props]. Match pattern from @reference." |
| **Fix bug** | "Fix [error] in @file. Root cause in @terminal. Follow @skills.md rules." |
| **Add test** | "Write tests for @file covering [cases]. Use [framework] pattern from @reference." |
| **Refactor** | "Refactor @file to [goal]. Split into [N] functions. No behavior change." |
| **Review** | "Review @file for [security/performance/style]. Flag issues with severity." |
| **Explain** | "Explain @code like I'm junior: problem, solution, when to use." |
| **Optimize** | "Optimize @file for [metric]. Current: [value]. Target: [value]. Measure with [tool]." |

---

## **Your 3-Step Action Plan**

**Today:**
1. Create `.cursor/skills.md` with your project rules
2. Pick ONE template from above
3. Use it for your next task

**This Week:**
1. Never prompt without `@` references
2. Always include constraints
3. Review every line AI generates

**This Month:**
1. Build your personal prompt arsenal
2. Refine your skills.md based on what worked
3. Measure productivity boost (you'll see it)

**Stop describing. Start directing.**