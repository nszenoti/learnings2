
# 🧠 Vibe Coding Prompt Library
> Claude Code vs Cursor — Templates, Patterns & Real Examples

---

## The One Rule That Explains Everything

| Tool | Context Source | Prompt Style |
|---|---|---|
| **Claude Code** | Finds it itself (agentic) | Plain English, intent-driven |
| **Cursor** | You supply it manually | Structured, context-rich |

> **Mental model:** Structured prompts = compensation for missing context.  
> When the tool gathers context itself, plain English is enough.

---

## Cursor Prompt Template (Universal)

```
Goal: [one sentence — what success looks like]
Context: @file1.ts @file2.ts @folder/
Current Behavior: [what it does now]
Desired Behavior: [what you want]
Constraints:
  - [what not to change]
  - [what not to break]
  - [no new deps / keep types / etc]
Acceptance Criteria:
  1. [verifiable thing 1]
  2. [verifiable thing 2]
Output: [file name / format / explanation needed]
```

## Claude Code Prompt Template (Universal)

```
[What you want in 1-3 sentences.]
[Any constraints — what not to change.]
[How to verify it worked — run tests, check endpoint, etc.]
```

---

## 🐛 Bug Fix

### Cursor
```
Goal: Fix 500 errors on /api/payments endpoint
Context: @routes/payments.ts @services/stripe.ts @middleware/auth.ts
Current Behavior: POST /api/payments returns 500 randomly
Error: "Cannot read properties of undefined (reading 'id')"
Constraints: Don't change the request/response interface
Output: Fixed code + explanation of root cause
```

### Claude Code
```
The /api/payments endpoint is throwing random 500 errors.
Error: "Cannot read properties of undefined (reading 'id')"
Find the root cause and fix it. Don't change the API interface.
```

---

## ✨ New Feature

### Cursor
```
Goal: Add pagination to GET /invoices
Context: @routes/invoices.ts @services/invoiceService.ts @types/api.ts
Current Behavior: Returns all invoices with no limit
Desired Behavior: Accept ?page=1&limit=20 query params
Constraints: No new dependencies, keep TypeScript types updated
Acceptance Criteria:
  1. Pagination works with page + limit params
  2. Existing filters still apply
  3. Sorting still functional
  4. No existing API contracts break
Output: Updated route + service + types
```

### Claude Code
```
Add pagination to the GET /invoices endpoint.
Use page and limit query params.
Make sure existing filters and sorting still work.
No new dependencies. Keep existing API contracts intact.
```

---

## ♻️ Refactor

### Cursor
```
Goal: Extract business logic from controller into service layer
Context: @controllers/userController.ts @services/ (folder pattern)
Current Pattern: Logic lives directly in controller methods
Target Pattern: Thin controller → delegates to UserService
Constraints:
  - Don't change public method signatures
  - Keep same error handling behavior
  - Structural change only, no behavior changes
Output: Refactored controller + new UserService file
```

### Claude Code
```
The userController is too large. Refactor it by moving 
business logic into a UserService.
Keep the controller thin — just routing and response.
No behavior changes, same error handling, same method signatures.
```

---

## 🔒 Auth & Security Review

### Cursor
```
Task: Security audit of authentication flow
Context: @middleware/auth.ts @routes/auth.ts @utils/jwt.ts @models/User.ts
Focus Areas:
  - Password hashing (bcrypt rounds, salting)
  - JWT expiry and refresh token handling
  - SQL injection risks
  - Session management
Constraints: Must meet HIPAA compliance
Output: Risk → Impact → Fix → Severity (Critical/High/Medium/Low)
```

### Claude Code
```
Do a full security review of our auth flow.
Focus on password hashing, JWT handling, SQL injection, 
and session management. We need HIPAA compliance.
Give findings ranked by severity with fixes for each.
```

---

## 🧪 Write Tests

### Cursor
```
Goal: Write unit tests for PaymentService
Context: @services/paymentService.ts @tests/userService.test.ts (reference style)
Framework: Jest + ts-jest
Cover:
  - Happy path: successful charge
  - Edge case: card declined
  - Edge case: network timeout
  - Error: invalid amount (negative or zero)
Constraints:
  - Mock Stripe SDK, no real API calls
  - Follow exact pattern of userService.test.ts
Output: New file — tests/paymentService.test.ts
```

### Claude Code
```
Write unit tests for PaymentService.
Cover happy path, card declined, network timeout, 
and invalid amounts. Mock the Stripe SDK.
Follow the same style as existing test files.
```

---

## 🗄️ Database & Migrations

### Cursor
```
Goal: Add soft-delete to users table
Context: @migrations/ (latest file) @models/User.ts @services/userService.ts
Change: Add deleted_at nullable timestamp column
Constraints:
  - Follow existing migration file naming convention
  - Update Prisma schema + regenerate client types
  - Update ALL queries to filter WHERE deleted_at IS NULL
  - Don't touch hard-delete logic elsewhere
Output: Migration file + updated model + updated service queries
```

### Claude Code
```
Add soft-delete to the users table.
Add a deleted_at nullable timestamp field.
Update the Prisma schema, create the migration,
and make sure all user queries filter out deleted records.
Don't change any hard-delete behavior elsewhere.
```

---

## 🎨 UI Component

### Cursor
```
Goal: Create reusable Button component
Context: @components/Input.tsx (follow this pattern) @tokens/design-tokens.ts
Stack: React + TypeScript + TailwindCSS
Props: variant (primary/secondary/ghost), size (sm/md/lg), disabled, loading, onClick
Constraints:
  - Use design tokens, not hardcoded colors
  - Match exact structure and export pattern of Input.tsx
  - Named + default export both
Output: components/Button.tsx + usage example
```

### Claude Code
```
Create a reusable Button component.
Support variant (primary/secondary/ghost), 
size (sm/md/lg), disabled, and loading states.
Match the style and pattern of existing components.
Use design tokens, not hardcoded colors.
```

---

## 📦 Migration (Class → Hooks)

### Cursor
```
Goal: Convert class component to functional with hooks
Context: @components/UserProfile.tsx
Migration Map:
  - this.state → useState
  - componentDidMount → useEffect (empty deps)
  - componentDidUpdate → useEffect (with deps)
  - componentWillUnmount → useEffect cleanup return
Constraints:
  - Keep identical prop interface
  - No logic changes, structural only
  - Don't change CSS class names
Output: Converted file, same filename
```

### Claude Code
```
Convert all class-based React components to functional 
components with hooks.
Keep the same prop interfaces and business logic.
Don't change any CSS class names.
Do them one file at a time and run tests between each.
```

---

## 🔍 Codebase Exploration

### Cursor
```
Goal: Understand the authentication flow end to end
Context: @middleware/auth.ts @routes/ @controllers/userController.ts
Question: How does a request get authenticated from entry to DB?
Output: Step-by-step flow with file + function names at each step
```

### Claude Code
```
Explain the authentication flow end to end.
Walk me through from incoming request to database check.
Include which files and functions are involved at each step.
```

---

## ⚡ Performance Optimization

### Cursor
```
Goal: Fix slow response on GET /products
Context: @routes/products.ts @services/productService.ts @models/Product.ts
Current Behavior: Response takes 3-4 seconds for 1000 items
Constraints:
  - No change to response shape
  - Don't add caching layer yet
  - Postgres DB, using Prisma ORM
Output: Optimized query + explanation of what was slow and why
```

### Claude Code
```
The GET /products endpoint takes 3-4 seconds for 1000 items.
Find what's making it slow and fix it.
Don't change the response shape or add a caching layer yet.
We're on Postgres with Prisma.
```

---

## 🧹 Code Review

### Cursor
```
Task: Code review before merging to main
Context: @src/checkout/ (entire folder)
Review For:
  - Logic bugs or edge cases missed
  - Security issues
  - Performance anti-patterns
  - Naming and readability
Constraints: Flag issues only, don't auto-fix
Output: Issue list with file:line, severity, and suggested fix
```

### Claude Code
```
Review the checkout module before we merge to main.
Look for logic bugs, security issues, performance problems,
and readability concerns.
Flag issues only — don't change anything yet.
Give me file, line number, severity, and a fix suggestion for each.
```

---

## 🔄 API Integration

### Cursor
```
Goal: Integrate Stripe webhook for payment.succeeded event
Context: @routes/webhooks.ts @services/orderService.ts @types/stripe.ts
Docs: @Docs (Stripe webhook verification guide)
Steps:
  1. Verify webhook signature
  2. Parse event type
  3. On payment.succeeded → update order status to paid
Constraints:
  - Use raw body for signature verification (not parsed JSON)
  - Add idempotency check — don't process same event twice
Output: New handler in webhooks.ts + updated orderService
```

### Claude Code
```
Integrate Stripe webhooks for the payment.succeeded event.
Verify the webhook signature, parse the event,
and update the order status to paid when it fires.
Add idempotency so we don't process the same event twice.
Use raw body for signature verification.
```

---

## 🌿 Git & PR Workflow

### Claude Code only (Claude Code can run git commands directly)
```
Look at what changed in the last 3 commits.
Write a clear PR description summarizing what changed,
why it changed, and any risks or things reviewers should focus on.
```

```
I'm about to merge to main. Run the tests, check for 
any lint errors, and tell me if it's safe to merge.
```

```
Create a new branch called feature/user-notifications,
make the changes we just discussed, and commit with a 
clear descriptive message.
```

---

## 🧠 Claude Code Power Prompts

> These work because Claude Code is agentic — it can explore, plan, and verify on its own.

```
# Explore first, then plan
Before making any changes, read the relevant files 
and give me a plan. I'll approve before you touch anything.
```

```
# Scope limiting (prevents going too broad)
Only look inside src/auth/ — don't touch anything outside that folder.
```

```
# Verification-first
Fix the bug, then run the tests and show me they pass.
Don't consider it done until the tests are green.
```

```
# Iterative large task
Migrate the REST endpoints to GraphQL one resolver at a time.
After each one, run the tests before moving to the next.
Stop and tell me if anything breaks.
```

```
# Repo orientation (first thing in a new project)
Map this repo for me. List key directories, what each does,
how to run and test it, and where the main entry points are.
```

---

## 📋 Cursor Power Tips

> These compensate for Cursor's passive context model.

```
# Always reference a similar existing file as a style guide
Context: @components/Input.tsx (follow this exact pattern)
```

```
# Break large tasks into steps explicitly
Step 1: Create the service file only, no controller changes yet.
Step 2: I'll review, then we do the controller.
```

```
# Prevent scope creep
Only modify the files I've attached. Don't touch anything else.
```

```
# Force a plan before code
Before writing any code, list the steps you'll take.
I'll confirm before you start.
```

```
# Give an example output format
Output format — one finding per line:
[File:Line] | [Severity] | [Issue] | [Fix]
```

---

## ⚖️ When to Use Which

| Scenario | Use Claude Code | Use Cursor |
|---|---|---|
| Multi-file refactor | ✅ | ⚠️ tedious |
| Quick one-file edit | ✅ | ✅ |
| Explore unfamiliar codebase | ✅ | ⚠️ need to @ many files |
| Build UI with visual diff | ⚠️ | ✅ inline diff view |
| Run tests + fix + verify loop | ✅ | ⚠️ manual |
| Autocomplete while typing | ❌ | ✅ |
| Git operations | ✅ | ⚠️ limited |
| Small targeted code change | ✅ | ✅ |
| Large autonomous task | ✅ | ⚠️ loses context |

---

## 🔑 Golden Rules

**For Claude Code**
1. Describe intent, not instructions — let it figure out the how
2. Always say what NOT to change
3. Ask it to verify (run tests, check endpoint)
4. Scope it when the task could get too broad
5. Use plain English — the more natural the better

**For Cursor**
1. Always @ mention relevant files
2. One goal per prompt — no multi-tasking
3. Include acceptance criteria for anything non-trivial
4. Show a reference file for style/pattern matching
5. Explicit constraints prevent silent scope creep

---

*Save this file. Reference it before every coding session.*  
*The best prompt is the one that gives the AI exactly what it can't find itself.*