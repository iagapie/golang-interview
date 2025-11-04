# GO/Golang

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
