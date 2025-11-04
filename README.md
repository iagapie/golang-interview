# GO / Golang

## GO

1. Likes / Dislikes about Go

Likes
  - Simplicity and readability: small language surface makes code easy to reason about.
  - Great stdlib (net/http, context, testing, etc.).
  - Excellent concurrency primitives (goroutines, channels) and easy deployment (static-ish binaries).
  - Fast compile times and good tooling (go fmt, vet, go test, pprof).

Dislikes
  - Error handling can be verbose (explicit if err != nil everywhere).
  - Generics were late and the ergonomics still need some adjustment in complex use-cases.
  - Package/module layout has many community conventions but no single enforced standard.
  - No language-level exceptions or destructors makes some patterns more manual.


2. Project folder structure (common patterns)

A typical microservice layout:

```
cmd/              # entrypoints (one subdir per command/service)
internal/         # private packages for this repo only
pkg/              # public packages (if you intend others to import)
api/              # proto/ swagger / api definitions
configs/          # config files/examples
scripts/          # helper scripts (build, deploy)
deploy/           # k8s manifests / terraform
build/            # CI artifacts, release helpers
test/             # integration/e2e helpers
```

Keep business logic in packages under internal/pkg, small `cmd/*` main functions.


3. internal directory — usage and special behaviour
  - internal makes packages importable only by code within the same module or parent tree (enforced by compiler).
  - Use it for implementation details you don’t want other modules to depend on (e.g., service internals, adapters).
  - Convention: internal/ + well-named subpackages (e.g., internal/cache, internal/db).


4. string type, concatenation, and efficient merging
  - `string` is an immutable read-only `byte` sequence (UTF-8 encoded by convention, but it’s just bytes).
  - Concatenation s1 + s2 creates a new string (allocates). Repeated naive concatenation on many strings is O(n²) in practice.
  - Efficient ways to join 100k strings:
  - Use strings.Builder — it pre-allocates and writes efficiently.
  - Or use `bytes.Buffer` then `buffer.String()` if you have bytes.
  - If you can, `strings.Join(slice, "")` is efficient because it computes total length and allocates once.
Example:

```go
var b strings.Builder
b.Grow(totalLen) // if known
for _, s := range parts {
    b.WriteString(s)
}
result := b.String()
```


5. Errors in Go
  - Errors are values implementing error (interface: Error() string).
  - Idiomatic handling: return `(T, error)` and check `if err != nil`.
  - Wrapping and unwrapping: use fmt.Errorf("...: %w", err) and errors.Is / errors.As for checks.
  - Sending error to HTTP client: translate to appropriate HTTP status and body—don’t expose internal error text directly. Example:
```go
if err != nil {
    http.Error(w, "internal server error", http.StatusInternalServerError)
    return
}
```
  - For APIs, use structured JSON errors with code/message and log the detailed error server-side.


6. Slices
  - Internal layout: a slice is a small header `{ptr *T, len int, cap int}` pointing to an underlying array on the heap.
  - Vs arrays: arrays are fixed-size values `[N]T` while slices are dynamic, reference-like views.
  - append may reallocate underlying array when capacity is exceeded; append may return a new slice value.
  - Concurrency: slices are not thread-safe. Concurrent reads are OK if the underlying data is immutable; concurrent writes or append while others read may race. Synchronize with mutexes or channels.
  - Avoid assumptions about pointer stability: append can move data.


7. Maps
  - Internal: hash table with buckets; Go’s map implementation uses open-addressing-like buckets with some chaining and relocation optimizations (implementation is optimized and evolved).
  - Buckets & hash: keys are hashed, placed into buckets; collisions handled in bucket structure; rehash/evacuation happens during grow.
  - What can be a key: any comparable type — primitives, pointers, structs/arrays composed of comparable fields. Slices, maps, and functions are not comparable, so cannot be keys.
  - Concurrency: maps are not safe for concurrent read/write — will panic or have data races. Use `sync.RWMutex + map` or `sync.Map` for concurrent use.
  - `sync.Map` vs `map + mutex`: `sync.Map` is optimized for scenarios with many readers and rare writes; regular `map + mutex` is often faster for general-purpose use.
  - SwissMap / optimizations: newer implementations or third-party maps (and improvements to stdlib) aim for better cache behavior (e.g., “Swiss tables”). Keep aware of Go runtime improvements but benchmark for your workload.


8. Channels
  - Kinds: unbuffered (synchronous) `make(chan T)` and buffered `make(chan T, n)`. Also channels can be closed.
  - Properties/axioms:
  - Unbuffered: send blocks until receive is ready and vice versa.
  - Buffered: send blocks only if buffer is full; receive blocks if buffer empty.
  - Closing: `close(ch)` signals no more values; receiving from closed channel yields zero value and `ok == false`.
  - Internal: channel is a runtime structure with queue/recv/send lists, optional circular buffer for buffered channels.
  - Channels do not use a single visible sync.Mutex in user code, but the runtime uses internal synchronization primitives.
  - Use channels for coordination and pipelines; avoid abusing them as locks for complex state.


9. Context (`context.Context`)
  - Purpose: carry cancellation, deadlines, and request-scoped values across API boundaries.
  - Tree structure: contexts are derived (context.WithCancel, WithDeadline, WithTimeout, WithValue) — children inherit cancellation and deadline from parents.
  - Cancelling a parent cancels all derived children. Cancelling a child does not affect the parent.
  - Best practice: pass ctx as first argument `func(ctx context.Context, ...)` and stop goroutines when `ctx.Done()` is closed.


10. Set and destructors
  - No built-in set type — use `map[T]struct{}` as idiomatic set (`map[string]struct{}{}`), or third-party packages.
  - No destructors / RAII: use `defer` for cleanup (closing files, unlocking mutexes).


11. Goroutines, scheduler, and leaks
  - Goroutine: lightweight user-space thread managed by Go runtime.
  - vs OS threads: goroutines are multiplexed onto OS threads by Go’s scheduler (M:N model).
  - Scheduler (GMP): G (goroutine), M (OS thread), P (processor/context for scheduling). Scheduler maps G ↔ M through P.
  - Goroutine states include runnable, running, syscall, waiting, etc.
  - GOMAXPROCS sets number of P’s (maximum number of OS threads executing Go code simultaneously); `runtime.GOMAXPROCS(0)` returns current.
  - Netpoller: runtime component to handle network I/O efficiently without blocking OS threads.
  - Leaks: goroutine leaks happen when goroutines hang waiting (channels, blocked I/O, context never cancelled). Mitigate by:
  - Using contexts with timeouts/cancellation.
  - Ensure goroutine exit conditions and `select` on `ctx.Done()`.
  - Monitoring (e.g., pprof goroutine profiles).
  - Using tools like errgroup when grouping goroutines.


12. Stacks vs Heap, escape analysis, GC
  - Stacks: goroutine stacks used to be small and grow dynamically; modern runtime uses segmented stacks and can grow/shrink.
  - Escape analysis: compiler determines whether a variable must be heap-allocated (escapes) or can stay on stack. Use `go build -gcflags='-m'` to inspect escape decisions.
  - GC: Go uses a concurrent, generational-ish mark-and-sweep GC optimized for low pause times. The runtime performs background marking and sweeping. Use GOGC tuning and profile with runtime/pprof and /debug/pprof/heap.
  - To check if variable escapes: `go build -gcflags="-m" ./...` and read compiler messages.


13. Mutexes and atomics
  - Mutexes: sync.Mutex (standard lock), sync.RWMutex (read-write lock), sync.Mutex is fast and fair-ish.
  - Atomic ops: sync/atomic for low-level lock-free primitives (atomic loads/stores/adds/compare-and-swap).
  - Use atomics for small counters/flags; use mutexes for structured complex state.
  - You can simulate a mutex with a channel (capacity 1) as a mutex token, but prefer stdlib sync.Mutex for clarity and performance.


14. sync.Once vs init()
  - `init()` runs at package init-time once per package (single-threaded during startup). Use for static initialization.
  - `sync.Once` runs a function exactly once at runtime and is safe for concurrent calls; use when lazy init at runtime is needed.


15. WaitGroup and sync.Pool
  - `sync.WaitGroup`: used to wait for a set of goroutines to finish.
  - Go 1.25 change: `sync.WaitGroup.Go(func())` was introduced as a convenience to start a goroutine while incrementing/decrementing the counter atomically (avoids common mistakes of forgetting Add/Done). Also go vet has analyzers to detect WaitGroup misuse.  ￼
  - sync.Pool: temporary object pool for reducing allocations of short-lived objects; objects in pool may be garbage-collected — not for long-lived state.


16. Value vs pointer receiver
  - Value receiver: method gets a copy — use when method doesn’t mutate receiver, and the type is small or logically a value.
  - Pointer receiver: use when method must mutate the receiver or to avoid copying large structs; also to satisfy interface implementations consistently, prefer pointer receivers if any method needs pointer.
  - Rule of thumb: If any method needs a pointer receiver, make all methods pointer receivers for consistency.


17. Interfaces and under-the-hood
  - interface is a pair: (type descriptor, value pointer). A non-empty interface stores dynamic type and a value.
  - Empty interface interface{} can hold any value.
  - Common stdlib interfaces: `io.Reader`, `io.Writer`, `fmt.Stringer`, `error`, `http.Handler`.
  - Place interfaces where they are consumed (prefer defining interfaces in the package that uses them), not where they’re implemented — this improves testability.
  - Compared to Java: Go interfaces are satisfied implicitly and are value-level, not nominal; no explicit implements declaration.


18. Mocks and testing
  - Mocks: lightweight fakes created by hand or using tools. Popular packages/tools:
  - testing package + table-driven tests (built-in).
  - gomock, mockery, testify/mock are commonly used (each has tradeoffs). Many Go devs prefer hand-written mocks for simplicity.
  - httptest for HTTP handlers.
  - Use testing/quick, httptest, net/http/httptest, and testify utilities as needed.


19. Inheritance in Go
  - No classical inheritance. Go uses composition and embedding (`type B struct { A }`) to reuse behavior and to promote fields/methods.


20. Daily-use packages (typical)
  - context, net/http, encoding/json, fmt, log (or structured logger), errors, sync, time, io, os, testing, runtime/pprof, plus third-party like chi/gorilla/mux, zap/logrus, sqlx/pgx.


21. Panic, defer, recover
  - panic unwinds the stack; `defer` runs during unwinding; recover inside a deferred function can capture a panic.
  - 3 rules for defer (practical):
	1. Use `defer` for cleanup (`file.Close()`, unlock, etc.) — it guarantees execution on return/panic.
	2. Don’t defer in very hot loops if performance/memory is critical (defer has cost).
	3. Avoid recover unless you can handle/translate the panic; keep panics for programmer errors and not for routine error handling.
  - Panic vs error: prefer returning errors; use panic for unrecoverable bugs or programmer mistakes. Use recover at top-level boundaries (e.g., server goroutine) to prevent whole process crash and log a stack trace.


22. Race condition vs data race
  - Race condition: logical concurrency bug where outcome depends on timing.
  - Data race: concurrent unsynchronized access to the same memory where at least one is a write — undefined behavior.
  - Tools: -race (race detector) run tests with go test -race or go run -race to detect data races.


23. Profiling Go code
  - net/http/pprof (import and expose handlers) or runtime/pprof programmatically.
  - Use go tool pprof to analyze CPU/heap/goroutine/block profiles.
  - pprof web UI or go tool `pprof -http=:8080` for interactive analysis.
  - Flamegraphs, allocations, goroutine stacks help diagnose hotspots and leaks.


24. Loggers and linters
  - Loggers: common choices — log (stdlib), structured: zap (uber), zerolog, logrus. Choice depends on performance and structure needs.
  - Linters: golangci-lint (meta-tool that bundles many linters) is widely used. Single linters: govet, staticcheck, golint (deprecated style), errcheck.


25. ORMs
  - Many devs avoid heavy ORMs. Common options:
  - Lightweight/query-focused: sqlx, pgx (Postgres driver + extras).
  - Full-featured ORMs: GORM, ent (codegen-first).
  - Whether you need an ORM depends on app complexity; many prefer sqlx or ent for type safety and explicit SQL.


26. Generics and go generate
  - Generics: added recently; useful for reusable data structures and algorithms. Use when they simplify code and keep types safe. They can add complexity in error messages.
  - go generate: used for code generation (protos, mocks, stringers). Useful in build pipelines.


27. Empty interface and empty struct
  - `interface{}` (empty interface) holds any value — used sparingly (loss of static typing).
  - `struct{}` (empty struct) is size zero; used as set value (`map[T]struct{}`) or signal channels (`chan struct{}`) — conveys intent and minimizes allocation.


28. Debugging Go programs
  - Tools: delve (dlv) — interactive debugger for stepping, breakpoints.
  - pprof, trace (runtime/trace) for tracing latency and scheduler events.
  - go test -race, go test -run for unit tests with instrumentation.
  - Logging and structured logs, and exporting traces to observability backends.


29. Quick note about `WaitGroup` changes in Go 1.25

Go 1.25 introduced a `sync.WaitGroup.Go(func())` convenience method so you can start a goroutine and have the waitgroup bookkeeping handled atomically — this reduces common mistakes of mismatched Add/Done. The Go release notes also added vet analyzers (e.g., waitgroup) to catch misplaced Add calls.



## Microservices / Patterns


1. If you start a project from scratch — monolith or microservices?

Start with a modular monolith. It’s simpler to develop, test and deploy, avoids distributed systems complexity and gives you room to split into services later once you have clear bounded contexts and scaling or organizational needs.


2. Advantages and disadvantages of microservices vs monoliths

Advantages (microservices): independent deploys, technology diversity per service, fault isolation, ability to scale parts independently, aligns with large teams.
Disadvantages (microservices): operational complexity, distributed transactions and debugging, higher latency, more infrastructure (service discovery, monitoring, CI/CD), data consistency challenges.
Monolith pros: simpler local dev, single deploy, easier transactions and refactoring, lower infra overhead. Cons: harder to scale just part of app, risk of large messy codebase and long deploys as team grows.


3. Example incident where difference was obvious

Example: a monolith database schema change accidentally blocked many features — full system outage during migration. In a microservice architecture with separate per-service storage and backward-compatible changes, the blast radius would be smaller and only one service would be impacted. Conversely, a microservices rollback can be complex if many services depend on a new contract; improper schema+contract management caused cascading failures in several teams.


4. How to decide how many and which microservices are needed

Split by business bounded contexts (domain-driven design): form services around cohesive capabilities (orders, auth, billing). Start with coarse services, observe coupling and scaling needs, then split by measured pain points (team ownership, latency, independent scaling, release cadence). Prefer small number initially; split when justified.


5. Shared Database in microservices — OK?

Generally discouraged. Shared DB couples services, blocks independent deploys, and creates ownership confusion. Use separate databases per service and communicate via APIs/events. If you must share a DB temporarily, treat it as technical debt and plan migration to owned stores.


6. How to do distributed transactions

Avoid distributed ACID when possible. Use patterns: Saga (choreography or orchestration) for long-running business transactions, compensating actions for rollback. For short-lived needs, use two-phase commit sparingly (rare, complex). Use idempotency, retries, and eventual consistency.


7. How to migrate a monolith to microservices — Strangler Fig pattern

Strangler Fig: incrementally replace parts of the monolith by routing specific functionality to new services while leaving the rest intact. Expose stable APIs, extract functionality, migrate data in steps, add anti-corruption layers/adapters, and cut over gradually. Automate tests and deploy new services behind a gateway or feature flag.


8. Microservice patterns (brief):
  - API Gateway: single entry point, request routing, auth, rate limiting, aggregation.
  - Saga: distributed transaction pattern using a sequence of local transactions + compensating actions.
  - Circuit Breaker: stop calling failing services to fail fast and allow recovery.
  - Fallback: provide default behavior when downstream fails.
  - Event-Driven Architecture: services communicate via events (pub/sub).
  - Sync/Async messaging: synchronous HTTP/gRPC for immediate responses; async messaging for decoupling and retries.
  - Transactional Outbox: write event to outbox table in same DB transaction, then publish to message broker.
  - CQRS: separate read and write models for scalability and simplified queries.
  - Event Sourcing: store state as a sequence of events; rebuild state from events.
  - Idempotency: design endpoints so retries don’t cause duplicate side effects.
  - Timeouts & Retries with jitter: avoid retry storms; use exponential backoff + jitter.
  - Rate Limiting: protect services and fair-share clients.


9. Concurrency patterns you remember (Go-focused)

Worker pool (bounded goroutine pool), fan-in / fan-out channels, pipelines (stages connected by channels), singleflight (de-duplicate concurrent work), actor-like loop (goroutine per entity), semaphore/limiters, context-based cancellation, select-based multiplexing, sync.Pool for reuse, mutexes/RWMutex/atomic for shared state.


10. How to add new fields to API and remove old ones

Follow backward/forward compatibility: add optional fields (nullable/defaults) — clients ignore unknown fields. Version only when breaking change unavoidable (v2). For removals: deprecate (announce), stop writing but keep reading support, provide migration window, then remove after clients migrate. Use feature flags and API version headers if needed.


11. Clean/Hexagonal/Onion architecture — roles explained

These are ways to structure code by dependency direction: core domain at center, infrastructure/adapters at outer layers.
  - Services / Use-cases (application layer): orchestrate domain logic, implement business operations.
  - Handlers (API adapters): HTTP/gRPC handlers that map transport to use-cases.
  - Repositories (ports/adapters): persistence interfaces in core, concrete DB adapters outside.
  - Layers / Adapters: translate between core domain and external systems.
Goal: keep business rules independent of frameworks and infrastructure.


12. What is dependency injection? Which DI have you used?

DI is providing dependencies (collaborators) to a component from the outside rather than instantiating them internally. In Go, DI is usually manual constructor injection (preferred), sometimes using fx, wire, dig for automation. I use constructor injection for clarity and testability; tools like google/wire or uber/fx for larger apps where wiring is repetitive.


13. DDD (Domain-Driven Design)

DDD emphasizes modeling software around the business domain: entities, value objects, aggregates, repositories, domain events, bounded contexts, ubiquitous language. Use it to align code structure with business concepts and ownership.


14. SOLID (and in Go), DRY, KISS, YAGNI
  - SOLID: apply principles where they help: Single Responsibility, Open/Closed, Liskov, Interface Segregation, Dependency Inversion — in Go keep interfaces small and defined by callers, prefer composition over inheritance.
  - DRY: avoid duplication but don’t prematurely abstract.
  - KISS: prefer simple clear designs.
  - YAGNI: don’t implement features until you need them.


15. What are sharding/partitioning/replication?
  - Sharding/partitioning: split data set horizontally across nodes by key to scale storage and throughput.
  - Replication: copy data across nodes for availability and read scalability (master-slave, multi-master). Use sharding + replication together for high scale.


16. C4 model. ADR (Architecture Decision Records)
  - C4: a set of diagrams (Context, Container, Component, Code) for visualizing software architecture at different abstraction levels.
  - ADR: concise documents recording architectural decisions, alternatives considered, and reasons — helpful for historical context and onboarding.


17. Query X is slow — what to do?

Profile: capture query plan, measure timings, check indexes, stats, cardinality, I/O vs CPU, examine locks, caches, and N+1 issues. Try EXPLAIN, add appropriate indexes, denormalize or precompute aggregations, use caching (query or materialized views), or paginate/limit results.


18. Query Y usually fast but sometimes slow — what to do?

Look for variability causes: cache warm-up, locks/contention, GC pauses, background jobs, spikes in load, network hiccups, stale prepared statements or plan changes. Collect traces, slow-query logs, p99 metrics; add timeout/retry, circuit breaker, query plan stabilization, and improve isolation (reduce lock scope).


19. What data structures do you know?

Arrays, slices, linked lists, stacks, queues, hash maps/dictionaries, trees (binary, AVL, red-black), heaps/priority queues, graphs, tries, bloom filters, Merkle trees, disjoint-set (union-find), skip lists, B-trees/B+ trees.


20. CAP / PACELC theorems with examples
  - CAP: in presence of network Partition, a distributed system must choose between Consistency or Availability. Example: choose CP (consistent but some requests fail) vs AP (available but might serve stale data).
  - PACELC: extends CAP: if Partition then tradeoff between Availability and Consistency; Else (no partition) tradeoff between Latency and Consistency. Example: Cassandra chooses AP (eventual consistency) to remain available under partitions; Spanner chooses CP with synchronous replication for strong consistency (higher latency).


21. Distributed hashing algorithms. Consistent Hashing

Consistent hashing maps keys and nodes onto a ring so minimal keys move when nodes join/leave. Widely used in caches (Memcached clusters) and DHTs (Chord). Techniques: virtual nodes to balance distribution.


22. How distributed lock works and why needed? Common problems

Distributed locks coordinate access to a shared resource across processes/nodes (e.g., leader election, single-writer). Implementations: Redis SETNX with expirations (with care), ZooKeeper ephemeral nodes, etcd leases. Common problems: deadlocks, clock skew, incorrect expiration leading to multiple holders, failure to renew, and correctness under network partitions — need to design with timeouts, leases, and fencing tokens.


23. Complexity and examples (insert, delete, search in list, hashmap, tree)
  - Array (unsorted): insert O(n) (shift), delete O(n), search O(n).
  - Singly linked list: insert O(1) at head, delete O(1) if node known, search O(n).
  - Hash map: average insert/delete/search O(1), worst-case O(n) with poor hash.
  - Binary search tree (balanced): insert/delete/search O(log n); unbalanced can be O(n).


24. Hash functions you know? Difference between hash and signature

Hash functions: MD5, SHA-1, SHA-2 family (SHA-256), SHA-3, MurmurHash, CityHash, xxHash. Cryptographic hashes (SHA-*) are collision-resistant; non-crypto (Murmur, xxHash) are fast for hash tables.
Hash vs signature: a hash is a deterministic digest; a signature is a cryptographic operation using a private key to sign a message (provides authenticity and non-repudiation), not just integrity.


25. Merkle Trees, Bloom filters, BadgerDB (for crypto)
  - Merkle trees: tree of hashes for efficient and verifiable integrity checks of large datasets (used in blockchains).
  - Bloom filters: probabilistic set membership test with false positives but no false negatives; used for fast existence checks.
  - BadgerDB: embeddable LSM-based key-value store in Go (used in some crypto projects) — good for high write throughput and local storage.


26. Difference between authorization and authentication
  - Authentication: proving identity (who you are).
  - Authorization: deciding whether an authenticated identity can perform an action (what you can do).


27. Authorization mechanisms in web & API (OAuth, JWT, SAML, etc.)
  - OAuth2: delegated authorization (access tokens, scopes).
  - OpenID Connect: identity layer over OAuth2.
  - JWT: self-contained tokens carrying claims; can be used for auth and session. Careful with signing, expiry, revocation.
  - SAML: XML-based single sign-on (enterprise).
Also API keys, mutual TLS, cookie-based sessions, RBAC/ABAC for access control.


28. Symmetric vs asymmetric encryption
  - Symmetric: same key for encryption/decryption (AES). Fast, used for bulk encryption; key distribution is a challenge.
  - Asymmetric: public/private key pair (RSA, ECDSA). Used for key exchange, signatures, and small payload encryption; slower but enables secure key negotiation.


29. Caching strategies
  - Cache-aside (lazy load): app checks cache, fetches DB on miss, writes cache.
  - Read-through: cache loads from DB automatically on miss.
  - Write-through: writes update cache synchronously with backing store.
  - Write-around: write directly to DB, bypass cache (avoids cache churn).
  - Write-ahead / write-behind: queue writes to DB asynchronously.
Controls: TTL, refresh-ahead, cache invalidation, cache warming.


30. Types of consistency
  - Strong consistency: reads see latest write (e.g., linearizability).
  - Weak consistency: no guarantees about freshness.
  - Eventual consistency: system converges to same state eventually.
  - Read-your-own-writes: a client sees its writes in subsequent reads.
  - Monotonic reads: once you see a value, you won’t see older ones later.
  - Causal consistency: causally-related operations are seen in order.


31. Rollout strategies
  - All-at-once: deploy everywhere (fast, risky).
  - Rolling update: update in batches.
  - Blue/Green: parallel environments, switch traffic.
  - Canary: small subset of users first, monitor then expand.
  - Feature flags: toggle features at runtime.
  - Shadow (mirror): send live traffic to new version without affecting responses.
  - A/B tests: different variants for experiments.


32. Alternatives to Transactional Outbox: CDC, Event Sourcing, Listen-to-yourself
  - CDC (Change Data Capture): capture DB changes and publish events (e.g., Debezium).
  - Event Sourcing: store events as primary data and derive state.
  - Listen to yourself: services read their own DB changes from stream rather than publish (variant of CDC). Each has tradeoffs in complexity and guarantees.


33. Rate limiting strategies
  - Fixed window: counts requests per fixed interval (simple, has edge burstiness).
  - Sliding window: smoother limits over sliding time window.
  - Token bucket: tokens refill at rate, allows bursts up to bucket capacity.
  - Leaky bucket: constant outflow rate, smooths bursts.
  - Semaphore-based: limit concurrent operations.


34. How to protect from errors in third-party APIs

Use timeouts, circuit breakers, fail-fast, exponential backoff with jitter for retries, rate limiting, bulkheads (isolate failures per subsystem), graceful degradation/fallbacks, defensive parsing, request hedging sparingly, and monitoring/alerts. Also cache responses where appropriate and set sensible deadlines in requests.
