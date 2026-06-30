
1. Keep claude.md file minimal 
2. add below section in claude md file
```
## Context management

- when context exceeds 56%, suggest starting a new conversation or using subagents for independent tasks
- One task per conversation. Finish, then start fresh. 
- Proactively recommend context-saving stratgies: use file reads instead of pasting, suggest /compact when context is heavy, recommend subagents for research tasks, and flag when a reference file would be better than inline instructions.
```