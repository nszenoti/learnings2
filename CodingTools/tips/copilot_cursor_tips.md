
# Essential Tips for Effective AI-Assisted Coding

Based on your current usage pattern (randomly selecting code and asking doubts), here's a strategic framework to maximize productivity with Cursor/Copilot.

## **When to Use What: A Decision Framework**

### **1. Tab/Autocomplete (Use 80% of the time)**
**When:** Writing new code line-by-line, completing boilerplate, or predictable patterns.

**Cursor:** Press `Tab` for suggestions across multiple files
**Copilot:** Let it autocomplete as you type

**Pro Tip:** Don't just accept—press `Tab` to see alternatives, then choose the best fit.

---

### **2. Chat (Use 15% of the time)**
**When:** 
- Explaining unfamiliar code
- Getting examples or pseudocode
- Refactoring small functions
- Debugging specific errors
- Asking "how do I..." questions

**How to invoke:**
```bash
# Cursor: Ctrl/Cmd + L (opens chat with selected code)
# Copilot: Ctrl/Cmd + I (inline chat) or sidebar chat
```

**Golden Rule:** Always select relevant code first—don't make the AI guess what you're talking about.

---

### **3. Agent Mode (Use 5% of the time—most powerful but expensive)**
**When:**
- Multi-file refactors
- Adding features that touch several components
- Running terminal commands
- Complex bug fixes requiring investigation

**When NOT to use:**
- Simple questions (wasteful)
- Single-line edits (overkill)
- When you don't understand the codebase yet

**Cursor:** `Ctrl/Cmd + K` → "Agent" tab
**Copilot:** Agent mode in chat interface

**Critical:** Always review agent changes file-by-file before accepting.

---

## **Context Mastery: The @ Symbol Strategy**

This is the single biggest productivity multiplier.

### **Cursor-Specific:**
```markdown
@files          # Reference specific files
@folders        # Reference entire directories  
@code           # Reference code symbols/functions
@docs           # Reference documentation
@web            # Search the web for current info
@git            # Reference git history
```

### **Copilot-Specific:**
```markdown
#codebase       # Reference entire codebase
#editor         # Reference current file
#terminal       # Reference terminal output
#file:path      # Reference specific file
```

**Real Example:**
Instead of: *"Why is this auth failing?"*

Use: *"Why is the auth failing in @auth.ts line 42? Check @config/env.ts for the JWT secret configuration."*

---

## **The `skills.md` Pattern & Documentation Strategy**

### **Create a `.cursor/skills.md` or `.github/copilot-instructions.md` file:**

```markdown
# Project AI Instructions

## Coding Standards
- Use TypeScript strict mode
- Prefer functional components with hooks
- Use Tailwind CSS, no inline styles
- Write unit tests for all utility functions

## Architecture
- Next.js 14 App Router structure
- Prisma ORM for database access
- Redis for caching,_ttl=3600
- Never expose API keys in frontend

## Common Patterns
- API calls go through /lib/api.ts
- Error handling uses custom AppError class
- Logging uses Winston with JSON format

## Project Context
- This is an e-commerce platform for digital products
- Payment processing via Stripe
- User sessions are cookie-based
```

**Why this works:** The AI automatically reads this file and adapts its suggestions to your specific patterns.

---

## **Prompt Engineering: From Amateur to Expert**

### **Beginner (What you're doing now):**
```
"Explain this code"
"Fix this error"
```

### **Intermediate (Context-aware):**
```
Explain this auth middleware @middleware/auth.ts 
Focus on token validation logic and potential security issues
```

### **Expert (Goal-oriented with constraints):**
```
Refactor the UserService class @services/UserService.ts to:
1. Reduce from 200 to <100 lines
2. Extract database queries to separate Repository class
3. Add JSDoc comments for all public methods
4. Maintain existing API (don't break tests)

Reference our error handling patterns @lib/errors.ts
Follow the repo structure established in @services/ProductService.ts
```

---

## **Workflow Optimization Tips**

### **1. The "Chat → Agent" Pipeline**
Start with Chat to explore solutions, then switch to Agent for implementation:
- **Chat:** "What are 3 ways to implement this feature?"
- **Chat:** "Explain the pros/cons of approach #2"
- **Agent:** "Implement approach #2 with tests"

### **2. Cursor's "Max Mode" Strategy**
**Use Max Mode when:**
- Debugging mysterious bugs
- Working with unfamiliar large codebases
- Complex refactoring needing full context

**Cost-saving tip:** Start in normal mode, only switch to Max if the AI is confused.

### **3. The 3-Message Rule**
If you're on your 3rd follow-up question, start a new chat. Copilot uses chat history, and old context confuses the AI.

### **4. Selection Size Matters**
- **1-10 lines:** Autocomplete or inline chat
- **10-50 lines:** Sidebar chat with selection
- **50+ lines:** Agent mode (Cursor) or multi-turn chat (Copilot)

---

## **Cost Management (Especially for Cursor)**

### **Cursor Pro Users:**
- **Stick to "Auto" model** for 90% of tasks—unlimited usage 
- **Premium models (Claude Opus)**: Reserve for architectural decisions only
- **Max Mode**: Use <5 times per day, it burns credits fast 
- **Monitor usage**: Check the usage counter in the bottom-right corner

### **Copilot Users:**
- **Free tier** is sufficient for most individual developers
- **Business plan** only needed for team policies and IP indemnification

---

## **Trust-Building Workflow**

From search results: "Build trust slowly. Use Copilot for non-critical paths first" 

**Week 1-2:** Use only for tests, documentation, and simple utilities
**Week 3-4:** Refactor existing code with AI suggestions
**Week 5+:** Let AI write new feature code (with thorough review)

---

## **The "Document & Refine" Habit**

Create a personal log file:

```markdown
# AI Usage Log

## 2025-01-19 - User Authentication Refactor
- **Prompt:** "Refactor auth middleware to use JWT instead of sessions"
- **AI Used:** Cursor Agent with Claude Sonnet
- **Result:** Good, but missed Redis cache invalidation
- **Adjustment:** Added manual step for cache clearing
- **Lesson:** Always ask AI to include cache invalidation in auth changes

## 2025-01-18 - API Client Generation
- **Prompt:** "Generate TypeScript client for /api/v2/users endpoint"
- **AI Used:** Copilot Chat
- **Result:** Perfect - matched existing patterns
- **Pattern to reuse:** Used @lib/api-client.ts as reference
```

This builds your personal playbook of what works.

---

## **Quick Reference: Feature Cheat Sheet**

| Task | Cursor | Copilot | Best Practice |
|------|--------|---------|---------------|
| **Boilerplate** | Tab | Autocomplete | Let it flow, review after 10 lines |
| **Explain code** | Chat | Chat | Select + ask "Explain like I'm 5" |
| **Debug error** | Chat + @terminal | #terminal | Paste error + relevant code selection |
| **Refactor function** | Inline chat | Inline chat | Ask for 3 options, pick best |
| **Multi-file change** | Agent | Agent mode | Break into steps, review each file |
| **New feature** | Agent with plan | Multi-turn chat | Ask for implementation plan first |
| **Code review** | @git diff | #codebase | Ask for security issues specifically |

---

## **Final Pro Tips**

1. **Voice is faster:** Use voice input for complex questions (both support it)
2. ** screenshots:** Paste screenshots of errors directly into chat
3. **Test-driven:** Ask AI to write tests *first*, then implementation
4. **The "Rubber Duck" method:** Explain your problem to AI before asking for solution—it often helps you solve it yourself
5. **Keyboard shortcuts:** Memorize `Ctrl+L` (Cursor chat) and `Ctrl+I` (Copilot inline) to reduce friction

Start by implementing just the `@` symbol context and `skills.md` file this week. That alone will 3x your effectiveness.