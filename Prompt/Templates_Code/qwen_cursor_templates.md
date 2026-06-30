
Here's a dense collection of short, battle-tested prompt templates optimized for LLM code generation. Copy-paste and adapt these patterns:

### Core Generation Patterns
```
Generate [type] that [verb] [objective] with constraints: [list]
```
```
Write minimal code to [task]. Requirements: [1], [2], [3]. No [anti-pattern].
```
```
Implement [feature] using [pattern/approach]. Edge cases: [list].
```
```
Produce production-ready [component] with: input validation, error handling, logging.
```

### Precision Boosters
```
Return ONLY code. No explanations.
```
```
Code only. Wrap in triple backticks with language identifier.
```
```
First reason step-by-step, THEN output final code.
```
```
Show 3 approaches ranked by [criteria]. Output best implementation.
```

### Debugging & Fixing
```
Diagnose root cause of [symptom]. Fix code below. Preserve interface.
[code block]
```
```
Why does this fail when [condition]? Provide corrected version.
[code block]
```
```
Add defensive checks to prevent [failure mode] in:
[code block]
```

### Refactoring
```
Refactor for [goal: readability/performance/testability]. Keep behavior identical.
[code block]
```
```
Extract [X] into reusable module. Minimize coupling.
[code block]
```
```
Convert to [pattern: factory/strategy/observer]. Show before/after.
```

### Testing Focus
```
Generate comprehensive test cases for [function]. Cover: happy path, edge cases [list], errors.
```
```
Write property-based tests for [invariant].
```
```
Create minimal repro for [bug description]. Isolate to <20 lines.
```

### Architecture & Design
```
Design interface for [module] supporting [operations]. Constraints: [list].
```
```
Propose 2 implementations for [problem]: tradeoffs [criteria]. Output preferred version.
```
```
Structure package for [domain] with separation: [layers]. Show directory + key abstractions.
```

### Optimization
```
Optimize [code] for [metric]. Current complexity: [X]. Target: [Y].
[code block]
```
```
Reduce allocations in hot path. Preserve semantics.
[code block]
```

### Safety & Constraints
```
Implement with zero dependencies. Stdlib only.
```
```
Thread-safe version. No global state.
```
```
Idempotent implementation. Safe for retries.
```
```
Validate all inputs against [schema/rules] before processing.
```

### Edge Case Enforcement
```
Handle these explicitly: [list edge cases]. Fail fast on invalid input.
```
```
Assume inputs are malicious. Sanitize [vectors].
```

### Pseudocode → Code
```
Translate to [language]:
[pseudocode]
Constraints: [list]
```

### API Design
```
Design REST/gRPC API for [resource]. Endpoints: [CRUD ops]. Auth: [method].
```
```
Create SDK client for [API]. Methods: [list]. Error handling: [strategy].
```

### Quick Iteration
```
Version 1: minimal viable. Version 2: add [feature]. Version 3: optimize [metric].
```
```
Draft → Review gaps → Finalize. Show all 3 stages.
```

### Anti-Pattern Avoidance
```
DO NOT: [list anti-patterns]. INSTEAD: [preferred approach].
```
```
Avoid [common pitfall]. Demonstrate correct pattern.
```

### Context Anchoring
```
You are senior [role]. Implement [task] for [audience/use case].
```
```
Code will run in [environment: browser/server/embedded]. Constraints: [list].
```

### Hybrid Reasoning
```
Step 1: Outline algorithm in 3 bullets
Step 2: Identify edge cases
Step 3: Output implementation
```

### Minimal Viable Prompt (for simple tasks)
```
[verb] [thing] that [does X]. [constraint].
```
*Example: "Parse CSV that handles quoted fields. O(1) memory."*

---

**Pro tip:** Combine templates. Example:
```
Generate thread-safe cache with TTL. Requirements: O(1) get/put, auto-expiry, no external deps. Return ONLY code.
```

The strongest prompts **constrain the solution space** (what TO do) AND **exclude failure modes** (what NOT to do) in <2 sentences. Start minimal, then layer constraints only when LLM drifts.