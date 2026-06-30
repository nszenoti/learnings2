
### 1. **The "Agent.md" / Project Guidelines Pattern**

Create a `CLAUDE.md`, `.junie/guidelines.md`, or similar file in your project root. This acts as a persistent system prompt for every interaction.

```
## Role
You are a [specific role] specializing in [tech stack].

## Directives
- Always explain reasoning briefly before suggesting changes
- Use clean, modern syntax following [specific framework] patterns
- Never skip documentation or comments
- Prefer [specific pattern] over [anti-pattern]

## Limitations
- Do not modify critical files without confirmation
- Avoid unnecessary dependencies
- Always run tests before marking a task complete
```

### 2. **The Plan-Act-Reflect Framework**

Break complex tasks into three phases:

1. **Plan**: "Come up with a plan and don't jump to implementation before I approve"
2. **Act**: Execute step by step with small, modular changes
3. **Reflect**: "Summarize what worked, what didn't, and what comes next"

### 3. **The "Generated Knowledge" Technique** (from Martin Fowler/Xu Hao)

Instead of asking for code immediately:
```
First, analyze the problem and generate an implementation strategy. 
Don't generate code yet—just the plan.
```

### 4. **Specific vs. Vague Prompting**

| ❌ Weak               | ✅ Strong                                                                                                                                                       |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "Fix the bug"        | "Add console.log statements in payment processing to track validation, charge, and email steps"                                                                |
| "Refactor this code" | "Extract user validation logic from @UserController.js into a ValidationService class using the patterns in @**tests**/helpers"                                |
| "Build a dashboard"  | "Create a responsive dashboard using React and Tailwind CSS with three metric widgets and a collapsible sidebar. Follow the patterns in @components/Dashboard" |
### 5. **The "Six Steps to Vibe Coding" Framework**

1. **Define the Persona**: "You're a senior AWS Serverless Python developer..."
2. **State the Problem Precisely**: Include functional and non-functional requirements
3. **Provide Context**: Link to documentation, examples, or existing code patterns
4. **Ask for a Plan First**: Force the agent to outline assumptions and approach
5. **Iterate by Model**: Switch between GPT-4o, Claude, Gemini for different reasoning styles
6. **Share the Prompt**: Version and reuse effective prompts across your team

## Quick Reference: Universal Best Practices

1. **Use `@` to reference files** (in Claude Code, Cursor): `@UserController.js`
2. **Paste error messages in full** rather than describing them
3. **Include screenshots** for UI issues—Claude can "see" them
4. **Stick to English** for prompts (multilingual eats tokens and reduces accuracy)
5. **Create new sessions** for distinct logical tasks rather than one endless conversation
6. **Add `#TODO(agent)` comments** in code, then ask the agent to implement all TODOs at once
7. **Ask for `git diff`** to verify completeness before finishing