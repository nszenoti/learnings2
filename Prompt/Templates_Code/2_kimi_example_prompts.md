
I'll create a massive collection of actual prompt examples you can copy-paste and adapt. These show you the raw language patterns that work.

---

## 🐛 **DEBUGGING & ERROR HANDLING**

```markdown
Trace this null pointer. Stacktrace shows line 47 in UserService.getProfile(). 
Recent change: added caching layer. 
Suspect: cache returns Optional.empty but downstream expects User object.
Fix without breaking existing cache consumers.
```

```markdown
Memory leak in production. Heap dump shows 2GB retained by HashMap in SessionManager.
Keys are user IDs, values are Session objects.
Sessions never removed. 
Find where cleanup should happen. 
Don't suggest WeakHashMap - need explicit lifecycle control.
```

```markdown
Race condition in account balance update. 
Two parallel transfers, same account, both read 1000, both write 900, should be 800.
Database: PostgreSQL. 
Isolation level: READ_COMMITTED.
Fix with optimistic locking. Show SQL + application code.
```

```markdown
Intermittent timeout calling payment gateway. 
99th percentile: 50ms. 
1% spikes: 30 seconds. 
No pattern by time of day. 
Suggest 3 diagnostic approaches, ordered by invasiveness.
```

```markdown
Log flooding: "Connection reset by peer" 5000x/minute. 
Source: HTTP client pool. 
Impact: disk full, real alerts buried. 
Immediate mitigation + root cause fix.
```

---

## 🏗️ **SYSTEM DESIGN**

```markdown
Design URL shortener. 
Requirements: 10M new URLs/day, read-heavy, 99.9% availability. 
Constraint: must fit in 3 servers max. 
Show data model, hash generation strategy, collision handling.
```

```markdown
Rate limiter for SMS API. 
Limits: 100/min per user, 1000/min per IP, 10K/min global. 
Needs to work across 4 load-balanced instances. 
Redis available. 
Prevent race conditions on counter increment.
```

```markdown
Real-time chat for 100k concurrent rooms. 
Messages must arrive in order per room. 
Presence indicators (online/typing). 
Last 50 messages on join. 
Don't use Kafka - need sub-100ms latency.
```

```markdown
Image processing pipeline. 
Upload → virus scan → resize (3 sizes) → watermark → CDN. 
5 images/second average, 50/second burst. 
Some operations fail (NSFW detection). 
Show queue design, retry logic, dead letter handling.
```

```markdown
Multi-tenant database strategy. 
10k tenants, 100MB-10GB data each. 
Requirement: tenant data isolation audit-proof. 
Query performance > operational simplicity. 
Compare row-level security vs schema-per-tenant vs DB-per-tenant.
```

---

## 💾 **DATABASE & STORAGE**

```markdown
Slow query: SELECT * FROM orders WHERE user_id = ? AND created_at > ? ORDER BY created_at DESC LIMIT 20. 
Table: 500M rows. 
Current: 8 seconds. 
Target: <100ms. 
Existing index: (user_id). 
Explain plan shows filesort. 
Fix with composite index. Show exact DDL.
```

```markdown
Deadlock in transfer between accounts. 
Transaction A: lock account 1, then 2. 
Transaction B: lock account 2, then 1. 
Fix with consistent ordering. 
Show before/after SQL. 
Handle case where account IDs not known upfront.
```

```markdown
Migration: add non-nullable column to 50M row table. 
PostgreSQL. 
Zero downtime. 
Current deployment takes 30 seconds. 
Step-by-step: add nullable → backfill → add constraint → deploy code.
```

```markdown
Cache warming strategy. 
Cache: Redis, 10GB. 
Source: MySQL, 500GB. 
Hot data: last 30 days active users. 
Cold start scenario: cache empty, traffic spike incoming. 
Prevent thundering herd.
```

```markdown
Time-series data: metrics every 10 seconds from 10k servers. 
Retention: raw 7 days, hourly 1 year, daily forever. 
Query pattern: single server last hour, or all servers last week. 
Schema design. 
Rollup strategy. 
Don't use specialized TSDB - plain PostgreSQL.
```

---

## 🔐 **SECURITY**

```markdown
JWT implementation review. 
Current: HS256, 1-hour expiry, refresh tokens 30 days. 
Store: localStorage. 
Find 3 vulnerabilities. 
Fix with minimal user impact.
```

```markdown
SQL injection in search feature. 
Code: "SELECT * FROM products WHERE name LIKE '%" + userInput + "%'". 
Input validation bypassed with Unicode normalization. 
Show 3 exploit payloads. 
Fix with parameterized query + input canonicalization.
```

```markdown
Secrets management. 
Currently: API keys in Git, database passwords in config files. 
Team: 12 engineers, 3 production environments. 
Rotation: never. 
Design: HashiCorp Vault integration. 
Migration plan without breaking running systems.
```

```markdown
OAuth2 flow security audit. 
Custom implementation. 
State parameter: random UUID, stored in cookie. 
Redirect URI: validated against whitelist. 
Find bypass. 
Suggest PKCE addition for mobile apps.
```

```markdown
Cryptographic agility. 
System uses AES-256-CBC, HMAC-SHA256. 
Requirement: support post-quantum algorithms within 2 years. 
Design: versioned ciphertext format. 
Migration: decrypt old, re-encrypt new. 
No downtime.
```

---

## ⚡ **PERFORMANCE**

```markdown
API latency regression. 
Baseline: p50 20ms, p99 80ms. 
Current: p50 25ms, p99 500ms. 
Changes last week: upgraded ORM, added request logging, new feature flag check. 
Profiling strategy. 
Identify likely culprit.
```

```markdown
Batch processing optimization. 
Process 1M records, current: 4 hours. 
Per-record: 3 DB queries, 1 external API call. 
API rate limit: 100/sec. 
DB connection pool: 10. 
Target: 30 minutes. 
Parallelization strategy. 
Backpressure handling.
```

```markdown
Frontend bundle: 5MB. 
Load time: 8 seconds on 3G. 
Lighthouse score: 45. 
Framework: React. 
Quick wins: code splitting, lazy loading, compression. 
Long-term: module federation for micro-frontends.
```

```markdown
GC pressure in JVM. 
Heap: 8GB. 
GC logs: 15% time in GC, frequent full GCs. 
Heap dump: 60% byte[], 20% char[]. 
Source: JSON serialization of large responses. 
Streaming alternative. 
Reduce allocation rate.
```

```markdown
CDN cache hit ratio: 60%. 
Target: 90%. 
Assets: versioned JS/CSS, user-specific images, API responses. 
Current headers: Cache-Control: max-age=3600. 
Vary: none. 
Analyze: query string variations, cookie impact. 
Fix strategy.
```

---

## 🧪 **TESTING**

```markdown
Generate test cases for password validation. 
Rules: min 8 chars, 1 upper, 1 lower, 1 digit, 1 special, no 3 consecutive identical, not in breach database (haveibeenpwned API). 
Boundary values. 
Equivalence partitions. 
Mock external API.
```

```markdown
Flaky test: "should send email on registration". 
Fails 1 in 20 runs. 
Error: "expected 1 email, found 0". 
Async processing. 
No explicit wait. 
Fix: deterministic synchronization. 
Don't use Thread.sleep.
```

```markdown
Contract test for payment provider integration. 
Consumer: our checkout service. 
Provider: Stripe API. 
Scenarios: successful charge, card declined, network timeout, idempotency key reuse. 
Pact framework structure.
```

```markdown
Load test scenario. 
Endpoint: POST /orders. 
Payload: 1KB JSON. 
Ramp: 0 to 1000 RPS over 5 minutes. 
Sustained: 1000 RPS for 10 minutes. 
Success criteria: p99 latency < 200ms, error rate < 0.1%, no memory growth > 20%. 
Gatling or k6 script.
```

```markdown
Mutation testing report. 
Line coverage: 85%. 
Mutation score: 40%. 
Surviving mutants: boundary condition changes, logical operator flips. 
Identify: weak assertions, missing edge cases. 
Priority fix order.
```

---

## 🔄 **DEPLOYMENT & DEVOPS**

```markdown
Blue-green deployment for stateful service. 
Problem: WebSocket connections dropped on switch. 
Sessions stored in memory. 
Requirement: zero downtime, connection migration. 
Solution: external session store + connection draining. 
Implementation steps.
```

```markdown
Database migration rollback failed. 
Migration: add column, backfill, add constraint. 
Backfill took 2 hours. 
Constraint addition failed (duplicate found). 
Rollback: column already exists, can't re-run migration. 
Manual recovery steps. 
Prevention: add constraint as NOT VALID, then validate separately.
```

```markdown
Canary deployment analysis. 
New version: 5% traffic. 
Error rate: 0.5% vs 0.1% baseline. 
Latency: same. 
Error type: NullPointerException in new feature. 
Auto-rollback criteria. 
Metric thresholds.
```

```markdown
Disaster recovery: primary region down. 
RTO: 1 hour. 
RPO: 5 minutes. 
Setup: active-passive, database async replication. 
Failover: promote replica, update DNS, redirect traffic. 
Data loss assessment. 
Failback procedure.
```

```markdown
Container image hardening. 
Current: 1.2GB, 500 CVEs (including critical in OpenSSL). 
Base: ubuntu:latest. 
Target: 200MB, 0 critical/high CVEs. 
Multi-stage build. 
Distroless base. 
Non-root user. 
Read-only filesystem.
```

---

## 🎛️ **CODE QUALITY & REFACTORING**

```markdown
Refactor: 500-line function processOrder(). 
Violations: 6 levels nesting, 12 parameters, 4 responsibilities, deep inheritance. 
Target: max 20 lines, 2 parameters, single responsibility. 
Extract classes: OrderValidator, PaymentProcessor, NotificationSender. 
Show before/after structure.
```

```markdown
Remove circular dependency. 
Package A → B → C → A. 
A: UserService. 
B: OrderService. 
C: NotificationService (needs User for email). 
Solution: event-driven, interface extraction, or dependency inversion. 
Preferred: domain events.
```

```markdown
Technical debt quantification. 
Codebase: 200k lines, 5 years old. 
Issues: 30% duplication, 100+ TODOs, 20% test coverage, no typing. 
Business pressure: features over maintenance. 
ROI argument: bug fix time, onboarding time, incident frequency. 
Prioritization matrix.
```

```markdown
API versioning strategy. 
Current: v1 in URL, breaking changes blocked. 
New requirement: rename field "userName" to "username", change date format. 
Options: URL versioning, header versioning, backward compatibility layer. 
Deprecation timeline. 
Client communication plan.
```

```markdown
Static analysis setup. 
Tools: SonarQube, ESLint, SpotBugs. 
Current: 1000+ warnings, ignored by developers. 
Problem: alert fatigue. 
Solution: severity gates, incremental enforcement, pre-commit hooks. 
Baseline: zero new warnings, legacy cleanup sprints.
```

---

## 🌐 **INTEGRATION & APIs**

```markdown
Idempotency key implementation. 
Client: mobile app, retry on timeout. 
Server: payment processing. 
Key: UUID in header. 
Storage: Redis, 24h TTL. 
Race condition: two identical requests arrive simultaneously. 
Solution: distributed lock or unique constraint.
```

```markdown
Webhook reliability. 
Consumer: 1000 customers, varying reliability. 
Current: fire-and-forget, 5% delivery failure. 
Requirements: at-least-once delivery, handle 4xx/5xx/timeout, no duplicate processing. 
Design: queue + exponential backoff + circuit breaker + idempotency.
```

```markdown
GraphQL N+1 problem. 
Query: users { orders { items { product } } }. 
Current: 1 query for users, N for orders, N*M for items. 
Solution: DataLoader batching. 
Show resolver implementation. 
Cache per-request.
```

```markdown
API composition pattern. 
Client needs: user profile + recent orders + recommendations + inventory status. 
4 separate microservices. 
Current: 4 sequential calls, 800ms total. 
Target: 200ms. 
Backend-for-frontend vs GraphQL federation vs client-side batching.
```

```markdown
Third-party API circuit breaker. 
Service: external payment provider. 
Failure modes: timeout (5s), 5xx errors, rate limit (429). 
States: closed, open, half-open. 
Thresholds: 50% error rate, 30s open duration. 
Fallback: queue for retry, notify user of delay.
```

---

## 📊 **MONITORING & OBSERVABILITY**

```markdown
SLI/SLO definition for search service. 
SLI: latency, availability, result relevance. 
Latency: p99 < 200ms for 95% of queries. 
Availability: 99.9% measured per month. 
Relevance: click-through rate > 80%. 
Error budget: 0.1% downtime = 43min/month. 
Alerting thresholds.
```

```markdown
Distributed tracing setup. 
Services: 15 microservices, 3 languages (Go, Java, Python). 
Propagation: W3C trace context. 
Sampling: 1% default, 100% for errors/slow traces. 
Storage: Jaeger with 7-day retention. 
Correlation with logs and metrics.
```

```markdown
Log aggregation query. 
Find: all errors for user U123 in last hour, across all services. 
Include: request path, response time, downstream calls. 
Exclude: health check noise. 
Format: timestamp, service, level, message, trace_id. 
Grafana Loki query.
```

```markdown
On-call runbook: database primary failover. 
Symptom: write latency > 10s, connection timeouts. 
Check: replication lag, disk I/O, lock waits. 
Action: promote replica, update connection strings, verify replication. 
Rollback: if data loss > 1 minute, revert to original primary.
```

```markdown
Chaos engineering experiment. 
Target: shopping cart service. 
Hypothesis: cache failure degrades gracefully to database. 
Attack: terminate 50% of cache nodes. 
Abort condition: p99 latency > 1s or error rate > 5%. 
Observability: cache hit rate, DB connection pool, queue depth.
```

---

## 🧩 **ALGORITHMS & DATA STRUCTURES**

```markdown
Implement LRU cache. 
Operations: get O(1), put O(1). 
Capacity: fixed. 
Eviction: least recently used. 
Data structures: HashMap + DoublyLinkedList. 
Thread-safety: not required. 
Language: pseudocode.
```

```markdown
Rate limiting: sliding window log. 
Limit: 100 requests per minute per user. 
Storage: Redis sorted set. 
Cleanup: automatic expiration. 
Precision vs memory trade-off vs fixed window. 
Edge case: burst at window boundary.
```

```markdown
Consistent hashing for cache sharding. 
Nodes: 4 servers. 
Keys: user IDs. 
Virtual nodes: 150 per server. 
Add node: minimal key remapping. 
Remove node: redistribute to remaining. 
Implementation: hash ring, binary search for node selection.
```

```markdown
Top-K frequent items. 
Stream: 1M events/second. 
Memory: 10MB limit. 
Approximate acceptable. 
Algorithm: Count-Min Sketch + heap. 
Error bound: 1% frequency, 0.1% probability.
```

```markdown
Distributed unique ID generation. 
Requirements: roughly sortable, 64-bit, no coordination per ID. 
Options: UUID v4 (not sortable), Snowflake (requires clock sync), database sequence (coordination). 
Solution: Snowflake with 10-bit machine ID, 41-bit timestamp (millis), 12-bit sequence. 
Clock drift handling.
```

---

## 🔧 **LANGUAGE-SPECIFIC (But Adaptable)**

```markdown
Go: goroutine leak detection. 
Symptom: memory grows, pprof shows 1M+ goroutines. 
Pattern: channel send without receive, or forgotten WaitGroup.Done(). 
Code review checklist. 
Static analysis: go vet, leaktest.
```

```markdown
Rust: lifetime error. 
Error: "borrowed value does not live long enough". 
Context: returning reference to local variable. 
Fix: return owned value, or use Rc/Arc for shared ownership. 
Explain ownership transfer.
```

```markdown
Python: GIL workaround for CPU-bound task. 
Current: multiprocessing, high memory overhead (fork). 
Alternative: subinterpreters (PEP 554), or rewrite hot path in C/Rust. 
Or: process pool with shared memory.
```

```markdown
TypeScript: strict null check migration. 
Codebase: 50k lines, `strictNullChecks: false`. 
Enable: 1000+ errors. 
Strategy: incremental strictness, `| undefined` annotations, non-null assertions for legacy, gradual removal.
```

```markdown
SQL: recursive CTE for org chart. 
Table: employees(id, name, manager_id). 
Query: all reports (direct + indirect) for manager M. 
Depth limit: prevent infinite loop. 
Cycle detection: manager_id = id.
```

---

## 🎯 **QUICK ONE-LINERS**

```markdown
Explain why this deadlocks: synchronized(a) { synchronized(b) } vs synchronized(b) { synchronized(a) }
```

```markdown
Compare mutex vs rwlock vs semaphore. When to use each. 3 examples.
```

```markdown
CAP theorem: choose 2 for payment system. Justify.
```

```markdown
Show 3 ways to handle missing data: NULL, sentinel value, Optional/Maybe. Trade-offs.
```

```markdown
Prevent double-submit: token pattern vs PRG vs disable button. Best for e-commerce.
```

```markdown
Eventual consistency: read-your-writes vs monotonic reads vs bounded staleness. Use cases.
```

```markdown
Backpressure strategies: drop, buffer, throttle, shed load. When to use which.
```

```markdown
Idempotency: same result vs same state. Which for payment, which for analytics.
```

```markdown
ACID vs BASE: give up consistency for availability. Concrete example.
```

```markdown
Saga pattern: choreography vs orchestration. Failure compensation.
```

---

## 💡 **PATTERNS TO NOTICE**

**Verb-first imperatives:**
- `Implement`, `Refactor`, `Design`, `Fix`, `Analyze`, `Compare`, `Optimize`, `Debug`
- No "Can you please..." or "I need help with..." → wastes tokens

**Constraint notation:**
- `Target: <100ms` not "It should be fast"
- `Zero downtime` not "Don't break anything"
- `O(1) space` not "Memory efficient"

**Explicit exclusions:**
- `Don't use WeakHashMap`
- `No Kafka`
- `Without breaking existing consumers`

**Output specification:**
- `Show before/after`
- `Pseudocode first`
- `JSON only`
- `Step-by-step`

**Context boundaries:**
- `Recent change: ...`
- `Current: ...`
- `Baseline: ...`

---

Copy these, modify the brackets, delete what you don't need. The structure matters more than the words.