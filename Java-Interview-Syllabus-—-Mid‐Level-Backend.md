# German Java Interview Syllabus — Mid-Level Backend

Ordered by interview weight. If time is short, do the five priority topics at the bottom first.

---

## 1. Core Java

*Highest priority. This is where mid-level candidates most often fail.*

### Collections
- [ ] `HashMap` internals — hashing, buckets, collision handling, treeification at 8, resize behaviour
- [ ] `ArrayList` vs `LinkedList` — actual performance characteristics, not the textbook answer
- [ ] `HashSet` vs `TreeSet` vs `LinkedHashSet`
- [ ] `equals` / `hashCode` contract and what breaks when you violate it
- [ ] `Comparable` vs `Comparator`
- [ ] Fail-fast iterators, `ConcurrentModificationException`

### Concurrency
- [ ] Thread lifecycle and states
- [ ] `synchronized` vs `ReentrantLock`
- [ ] `volatile` and the Java memory model — visibility vs atomicity
- [ ] `ExecutorService`, thread pool types, pool sizing
- [ ] `CompletableFuture` — composition, exception handling
- [ ] `ConcurrentHashMap` internals
- [ ] `AtomicInteger`, CAS operations
- [ ] Deadlock, livelock, starvation — causes and prevention
- [ ] Virtual threads (Java 21) — what they solve, when not to use them

### Language features
- [ ] Streams — lazy evaluation, intermediate vs terminal ops, when streams hurt readability
- [ ] `Optional` used correctly (not as a field, not `.get()`)
- [ ] Generics, type erasure, PECS (`? extends` / `? super`)
- [ ] Immutability and defensive copying
- [ ] Records, sealed classes, pattern matching in `switch`
- [ ] Checked vs unchecked exceptions — and the design argument on both sides
- [ ] try-with-resources, `AutoCloseable`

### JVM
- [ ] Heap vs stack, object allocation
- [ ] Generational GC, G1 vs ZGC
- [ ] Memory leaks in long-running services
- [ ] `OutOfMemoryError` variants and what each means
- [ ] Basic profiling awareness (JFR, heap dumps)

---

## 2. Spring & Spring Boot

### Core container
- [ ] IoC and dependency injection
- [ ] Constructor vs field injection — and why constructor wins
- [ ] Bean scopes (singleton, prototype, request)
- [ ] Bean lifecycle, `@PostConstruct`, `@PreDestroy`
- [ ] `@Qualifier`, `@Primary`
- [ ] `@Conditional` and conditional beans
- [ ] How auto-configuration actually works
- [ ] `@ConfigurationProperties`, profiles, config precedence order

### AOP
- [ ] Proxy mechanics — JDK dynamic proxies vs CGLIB
- [ ] **Why self-invocation breaks `@Transactional`** — asked constantly
- [ ] Custom aspects, pointcuts, advice types

### Data access
- [ ] Spring Data JPA repositories, derived query methods
- [ ] `@Query` — JPQL vs native
- [ ] Entity lifecycle states (transient, managed, detached, removed)
- [ ] Persistence context, first-level cache, dirty checking
- [ ] `flush()` vs `clear()`

### Transactions
- [ ] Propagation: `REQUIRED`, `REQUIRES_NEW`, `NESTED`, `MANDATORY`, `SUPPORTS`, `NEVER`
- [ ] Isolation levels and which anomaly each prevents
- [ ] Rollback rules — why checked exceptions don't roll back by default
- [ ] Read-only transactions
- [ ] Transaction boundaries in a layered architecture

### Web layer
- [ ] REST design, correct status codes
- [ ] `@RestControllerAdvice`, global exception handling
- [ ] Bean Validation (`@Valid`, custom validators)
- [ ] RFC 9457 Problem Details
- [ ] Content negotiation
- [ ] `RestClient` / `WebClient`
- [ ] API versioning strategies

### Security
- [ ] Filter chain architecture
- [ ] JWT flow — issuing, validating, refresh
- [ ] OAuth2 and OIDC concepts
- [ ] `@PreAuthorize`, method-level security
- [ ] CORS
- [ ] CSRF — and when it actually matters for a stateless API

### Testing
- [ ] `@SpringBootTest` vs slices (`@WebMvcTest`, `@DataJpaTest`)
- [ ] `@MockBean` vs plain Mockito
- [ ] Testcontainers
- [ ] WireMock for external services
- [ ] Test transaction rollback behaviour

### Know these exist, with an opinion
- [ ] Spring Batch
- [ ] Caching abstraction (`@Cacheable`)
- [ ] Resilience4j — circuit breaker, retry, bulkhead
- [ ] Actuator endpoints
- [ ] WebFlux — a defensible one-paragraph view, even without deep skill

---

## 3. Databases & SQL

### SQL
- [ ] Joins (all types), `GROUP BY`, `HAVING`
- [ ] Window functions
- [ ] Subqueries vs CTEs
- [ ] Aggregations and their performance implications

### Performance
- [ ] B-tree indexes, how they work
- [ ] Composite index column order
- [ ] Covering indexes
- [ ] When an index hurts (write amplification)
- [ ] `EXPLAIN` / `EXPLAIN ANALYZE` — reading a query plan

### Design & correctness
- [ ] Normalization, and when to deliberately denormalize
- [ ] ACID properties
- [ ] MVCC in PostgreSQL
- [ ] Deadlocks — detection and avoidance
- [ ] Optimistic locking (`@Version`) vs pessimistic locking

### JPA performance
- [ ] N+1 problem — detecting and fixing
- [ ] `LAZY` vs `EAGER` fetching
- [ ] `@EntityGraph`, `JOIN FETCH`
- [ ] Batch inserts and `hibernate.jdbc.batch_size`
- [ ] `LazyInitializationException` — cause and correct fix
- [ ] Flyway vs Liquibase
- [ ] Zero-downtime schema migration strategy

---

## 4. Distributed Systems & Architecture

- [ ] Microservices vs modular monolith — the real trade-off
- [ ] Hexagonal / clean architecture
- [ ] DDD basics: aggregate, bounded context, value object, entity
- [ ] Idempotency — design and implementation
- [ ] At-least-once vs at-most-once vs exactly-once delivery
- [ ] Transactional outbox pattern
- [ ] Saga pattern (choreography vs orchestration)
- [ ] CAP theorem, eventual consistency
- [ ] Kafka — partitions, consumer groups, offsets, rebalancing, ordering guarantees, DLQ
- [ ] Caching strategies and invalidation
- [ ] Distributed locks
- [ ] Rate limiting — token bucket vs sliding window vs leaky bucket
- [ ] Circuit breakers, retries with exponential backoff and jitter
- [ ] Graceful degradation, fail-open vs fail-closed

---

## 5. Tooling & DevOps

- [ ] Docker, multi-stage builds, image size optimization
- [ ] Kubernetes concepts — pod, deployment, service, configmap, secret, liveness/readiness probes (conceptual depth is enough)
- [ ] CI/CD pipeline design
- [ ] GitLab CI syntax (more common in Germany than GitHub Actions)
- [ ] Maven lifecycle, dependency resolution, dependency conflicts
- [ ] Git — rebase vs merge, conflict resolution, branching strategy
- [ ] Observability — metrics vs logs vs traces
- [ ] Prometheus, structured logging, correlation IDs

---

## 6. System Design

One exercise per week, **spoken aloud**, timed to 45 minutes.

Practice problems:
- [ ] Payment processing system
- [ ] URL shortener
- [ ] Distributed rate limiter
- [ ] Notification service
- [ ] Idempotent order API

For each, cover: requirements clarification → API contract → data model → scaling → failure modes → trade-offs made.

Your Cashfree payouts background is a genuine advantage in this round. Use concrete examples from it.

---

## Priority Order

If time is limited, do these five first — they carry most of the interview weight:

1. **Core Java** — concurrency and collections
2. **Transactions** — propagation and isolation
3. **JPA performance** — N+1, fetching, locking
4. **Spring internals** — AOP proxies, auto-configuration
5. **SQL indexing** and query plans

Then system design.

---

## Coverage Gaps vs the SEPA Portfolio Project

The project teaches: DI, config, JPA basics, transactions, scheduling, REST, Kafka, Actuator, testing slices, auto-config basics.

The project does **not** teach: core Java internals, transaction propagation edge cases, JPA performance tuning, AOP proxy behaviour, bean lifecycle details, SQL indexing, or system design.

Treat those as separate study. Adding a slim Spring Security layer to the project closes the single largest gap.