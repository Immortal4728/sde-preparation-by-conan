# 🗺️ Backend Roadmap (Basic → Advanced)

- **01 — Web & Maven Foundations:** Maven lifecycle, dependency conflicts, Fat JARs, Tomcat threads, `DispatcherServlet`, Filters vs Interceptors.
- **02 — Spring Core & Boot:** IoC container, Constructor vs Field injection, Bean Scopes & Lifecycle, Circular Dependencies, Auto-Configuration, Spring AOP Proxies.
- **03 — REST APIs & Validation:** RESTful URLs/status codes, DTOs vs Entities, Jakarta Bean Validation, Pageable pagination, Global Exception Handling.
- **04 — JPA, Hibernate & Transactions:** HikariCP pool, Persistence Context & Dirty Checking, Lazy vs Eager, **N+1 Query fixes**, `@Transactional` proxy traps, Optimistic/Pessimistic locks.
- **05 — Security & Auth:** `SecurityFilterChain`, BCrypt, Stateless JWT filter flow, Access vs Refresh tokens, RBAC, OAuth 2.0 overview.
- **06 — Testing, Caching & Async:** JUnit 5 + Mockito, MockMvc slice tests, Testcontainers, Redis `@Cacheable`/`@CacheEvict`, `@Async` pools, Actuator.
- **07 — Microservices & Kafka:** Synchronous (`RestClient`/`WebClient`/`Feign`) vs Async (Kafka Topics/Groups/DLQ), Resilience4j Circuit Breaker, Outbox & Saga patterns.
- **08 — Git, Docker & Linux:** Git workflows (`rebase`, `reset`, `revert`), multi-stage `Dockerfile`, `docker-compose`, production log/port inspection.

