# ⚙️ Backend Engineering (Basic → Advanced, SDE-1)

You don't master backend engineering by slapping `@Autowired`, `@Transactional`, and `@RestController` onto classes without knowing what happens underneath.
You master backend by tracing **how an HTTP request enters Tomcat, passes through Security Filters, triggers Spring AOP proxies, executes Hibernate SQL against HikariCP, and scales safely across Redis, Kafka, and Microservices.**

**A pattern-first, basic-to-advanced Java Backend guide built to take you from zero to interview-ready.**

---

## 🧠 Learning Philosophy

```text
Understand the Underlying Problem → See How Spring/Hibernate Solves It → Spot the Hidden Proxy/SQL/Thread Trap → Build & Debug
```

---

## 🗺️ The 8-Module Path (Basic → Advanced)

| Module | Topic | Level | Focus |
|---|---|---|---|
| 01 | [Web & Maven Foundations](./01-web-and-maven-foundations/README.md) | **Basic** | Maven `pom.xml`, Fat JARs, Tomcat Thread Pool, Servlets, Filters |
| 02 | [Spring Core & Spring Boot Internals](./02-spring-core-and-boot/README.md) | **Basic → Core** | IoC/DI, Bean Lifecycle, Auto-Config, Spring AOP Proxies |
| 03 | [REST APIs, Validation & Error Handling](./03-rest-apis-validation-and-error-handling/README.md) | **Core** | DTOs, `@Valid`, Pagination, `@RestControllerAdvice`, Idempotency |
| 04 | [JPA, Hibernate & Transactions](./04-jpa-hibernate-and-transactions/README.md) | **Core → High** | HikariCP, Entity Lifecycle, **N+1 Problem**, `@Transactional` Traps, Locks |
| 05 | [Security, JWT & OAuth 2.0](./05-security-jwt-and-oauth2/README.md) | **Core → High** | `SecurityFilterChain`, BCrypt, Stateless JWT + Refresh Tokens, CORS |
| 06 | [Testing, Redis Caching & Async](./06-testing-caching-and-async/README.md) | **Intermediate** | JUnit 5/Mockito, Testcontainers, `@Cacheable`, `@Async`, Actuator |
| 07 | [Microservices & Event-Driven Kafka](./07-microservices-and-messaging/README.md) | **Advanced** | API Gateway, Feign/WebClient, Spring Kafka, DLQ, Circuit Breaker, Outbox |
| 08 | [Git, Docker & Linux Essentials](./08-docker-git-and-deployment/README.md) | **Practical** | `merge`/`rebase`, `Dockerfile`, `docker-compose` (Postgres+Redis), CLI |

Supporting folders:
- `debugging-lab/` — Hands-on experiments that break Spring proxies, N+1 queries, and `@Transactional` rollback rules on purpose.
- `exercises/` — Architecture, bug-hunting, and implementation challenges (with separate `solutions/`).

See [ROADMAP.md](./ROADMAP.md) and [PROGRESS.md](./PROGRESS.md).

