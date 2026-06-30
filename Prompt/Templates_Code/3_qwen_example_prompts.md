
Here are 70+ concrete, production-tested prompt examples across coding scenarios. Study the phrasing patterns, constraint ordering, and vocabulary—not the content itself. Copy-paste friendly:

---

### 🔹 Minimal Functions
```
Write a function that returns the median of a stream of numbers in O(log n) amortized time. Use two heaps. No external libraries.
```
```
Implement deep equality comparison for nested objects/arrays. Handle cycles, dates, regexes. Return boolean only.
```
```
Create a function that throttles API calls to max 5 concurrent requests. Preserve call order. Return promise chain.
```

### 🔹 Algorithms
```
Implement topological sort for directed graph. Input: adjacency list. Output: node order or error if cycle detected.
```
```
Write Boyer-Moore substring search. Return first match index or -1. O(n+m) worst case.
```
```
Generate all valid IP addresses from digit string. Backtracking solution. No leading zeros except "0" itself.
```

### 🔹 Data Structures
```
Build LRU cache with O(1) get/put. Capacity eviction. Expose get(key), put(key,value). No built-in Map/OrderedDict.
```
```
Implement concurrent-safe ring buffer. Methods: write(bytes), read(n). Block on empty/full. No data loss on overflow.
```
```
Design prefix trie supporting insert(word), search(word), startsWith(prefix). Case-insensitive. Space-optimized.
```

### 🔹 Parsing & Validation
```
Parse RFC3339 timestamp string to Unix ms. Strict validation. Reject invalid dates/tz. Return number or throw Error.
```
```
Validate JSON against schema without libraries. Schema supports: type, required, min/max, pattern. Return {valid, errors[]}.
```
```
Extract all URLs from HTML string. Handle href/src attributes. Decode HTML entities. Deduplicate results.
```

### 🔹 Error Handling & Safety
```
Implement retry-with-exponential-backoff. Max 3 attempts. Retry only on network errors (ECONNRESET, ETIMEDOUT). Preserve stack traces.
```
```
Write file copy function that fails atomically. Never leave partial files. Use temp file + rename. Handle ENOSPC mid-copy.
```
```
Sanitize user input for SQL interpolation. Escape single quotes, null bytes, backslashes. Return safe string. No parameterized queries.
```

### 🔹 Concurrency & Async
```
Create worker pool with 4 threads. Process queue of tasks. Graceful shutdown: finish in-flight tasks, reject new ones. No thread leaks.
```
```
Implement async mutex with timeout. acquire(timeoutMs) → Promise<boolean>. Prevent deadlocks. Fair queuing.
```
```
Debounce function with leading/trailing edge control. Cancel pending invocation. Expose cancel() method.
```

### 🔹 System Design Snippets
```
Design rate limiter for API keys. Sliding window log algorithm. 100 requests/minute per key. O(1) check. Evict old timestamps.
```
```
Build circuit breaker with states: closed → open → half-open. Trip after 5 failures in 30s. Auto-reset after 60s.
```
```
Implement consistent hashing ring for 1000 nodes. Support addNode/removeNode with minimal key remapping. Virtual nodes=100.
```

### 🔹 Debugging & Fixes
```
Fix race condition in this counter increment. Preserve async interface. No lost updates under concurrent calls.
[code block]
```
```
Why does this binary search infinite loop on [1,3,5] target=2? Correct the bounds logic. Keep O(log n).
[code block]
```
```
Patch SQL injection vulnerability in query builder. Never interpolate raw strings. Use parameter placeholders.
[code block]
```

### 🔹 Refactoring
```
Refactor nested callbacks to async/await. Preserve exact behavior and error semantics. No logic changes.
[code block]
```
```
Extract payment processing into strategy pattern. Support PayPal, Stripe, Crypto. Isolate vendor SDKs behind interface.
[code block]
```
```
Convert recursive directory traversal to iterative. Prevent stack overflow on deep paths. Maintain same output order.
[code block]
```

### 🔹 Testing
```
Generate test cases for URL parser. Cover: valid URLs, IPv6, query params, fragments, edge cases (null bytes, unicode), invalid formats.
```
```
Write fuzz test for JSON serializer. Mutate inputs: deep nesting, circular refs, special numbers (NaN, Infinity). Assert no crashes.
```
```
Create property test: "deserialized object equals original". Test 1000 random objects with strings/numbers/arrays/nested.
```

### 🔹 Performance
```
Optimize this O(n²) anagram finder to O(n log n). Use sorting + hashmap. Preserve input order in output groups.
[code block]
```
```
Reduce memory allocations in CSV parser. Reuse buffers. Zero-copy where possible. Profile shows 80% time in GC.
[code block]
```
```
Speed up prime sieve to handle 10⁸. Bit array optimization. Cache-friendly iteration. Sub-second runtime.
```

### 🔹 Edge Cases Explicit
```
Handle these inputs explicitly: empty string, null, undefined, NaN, Infinity, -0, Symbol, BigInt. Return consistent error type.
```
```
Support timezones: UTC, EST, PST, +05:30, -03:45. DST transitions. Leap seconds. Invalid offsets → throw.
```
```
Gracefully handle: network timeout, 429 rate limit, 5xx server errors, malformed responses, gzipped bodies.
```

### 🔹 Constraints & Anti-Patterns
```
DO NOT use recursion, regex, or built-in sort. Implement quicksort iteratively with explicit stack. In-place.
```
```
Zero dependencies. Only language stdlib. No npm/pip/maven packages. Comment external deps if unavoidable.
```
```
Avoid global state. Pure functions only. No side effects except I/O. Deterministic output for same input.
```

### 🔹 API Design
```
Design HTTP client interface: get/post/put/delete. Automatic retries, timeout=5s, JSON serialization. Middleware support for auth/logging.
```
```
Create event emitter with on/emit/off/once. Prevent memory leaks: auto-remove listeners after emit. Max listeners warning at 100.
```
```
Build fluent query builder: where().orderBy().limit(). Build SQL string. Prevent injection. toString() returns final query.
```

### 🔹 Idempotency & Reliability
```
Make payment processing idempotent. Accept idempotency-key header. Deduplicate requests within 24h. Exactly-once semantics.
```
```
Implement at-least-once message delivery. Acknowledge after processing. Retry on failure with backoff. No message loss.
```

### 🔹 Serialization
```
Serialize DAG to JSON without duplicating shared nodes. Assign $ref IDs to repeated objects. Support deserialization round-trip.
```
```
Compress 10-digit phone numbers to 4 bytes. Lossless. Support 0000000000–9999999999 range. Bit-packing allowed.
```

### 🔹 Security Hardening
```
Hash passwords with Argon2id. Parameters: time=3, memory=64MB, parallelism=4. Include salt generation. Verify function.
```
```
Validate JWT signature with HMAC-SHA256. Check exp/nbf claims. Reject algorithms other than HS256. Constant-time comparison.
```

### 🔹 Minimal Output Control
```
Return ONLY the function implementation. No comments, tests, or examples. Triple backticks with language identifier.
```
```
Output code block only. No markdown, no explanations, no warnings. Start with ```python.
```
```
First output algorithm steps in 3 bullets. Then output final code. No other text.
```

### 🔹 Hybrid Reasoning
```
Step 1: Identify failure modes for file upload
Step 2: Design validation layers (size, type, virus scan)
Step 3: Output upload handler with error codes
```
```
Compare approaches: regex vs state machine for email validation. Tradeoffs: readability, RFC compliance, performance. Output best implementation.
```

### 🔹 Real-World Constraints
```
Code runs in browser extension content script. No Node.js APIs. Max 50ms execution time. No external network calls.
```
```
Embedded system: 64KB RAM limit. No dynamic allocation after init. Fixed-size buffers only. Watchdog-safe (no infinite loops).
```
```
Lambda function: cold start <1s. Bundle size <10MB. No global state between invocations. Idempotent.
```

### 🔹 Quick Iteration Patterns
```
V1: Basic version with linear search
V2: Add binary search optimization
V3: Add caching layer
Output only V3 final code.
```
```
Draft → list 3 edge cases missed → corrected version. Show all stages.
```

### 🔹 Vocabulary Patterns to Steal
- **Precision verbs**: *enforce, guarantee, preserve, prevent, reject, deduplicate, normalize*
- **Constraint phrasing**: *"O(1) get/put", "no data loss", "fail fast", "zero-copy", "exactly-once"*
- **Anti-pattern blocking**: *"DO NOT use X. INSTEAD use Y."*
- **Explicit scope**: *"Return ONLY...", "No explanations", "Code block only"*
- **Failure mode listing**: *"Handle: empty input, null, timeout, 429, malformed response"*

---

### 💡 Key Phrasing Insights
1. **Lead with action verb**: "Implement", "Build", "Fix", "Generate" — not "Can you..."
2. **Constraints after comma**: Keep requirements tight and scannable
3. **Explicit negatives**: "No recursion", "No global state" prevents common failures
4. **Complexity specs**: "O(log n)", "sub-second", "zero allocations" anchor expectations
5. **Output control**: "ONLY code", "no comments" reduces noise for tooling

Mix and match these patterns. Strong prompts = **action verb + precise scope + constraints + output control** in ≤2 lines.