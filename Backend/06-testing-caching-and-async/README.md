# 🧪 Module 06: Testing, Redis Caching & Async Execution

> Production backend engineers test business logic fast (**JUnit 5 + Mockito + Testcontainers**), eliminate DB bottlenecks (**Redis `@Cacheable`**), offload slow work (**`@Async`**), and expose health metrics (**Actuator**).

---

## 🗺️ Module Structure

| Document | Focus | Key Question |
|---|---|---|
| [01 — Unit & Integration Testing](./01-unit-and-integration-testing.md) | JUnit 5, Mockito (`@Mock`/`@InjectMocks`), `@WebMvcTest` vs `@DataJpaTest` vs `@SpringBootTest` + Testcontainers | *"When should you write a pure Mockito unit test vs spinning up Spring + Postgres via Testcontainers?"* |
| [02 — Redis Caching, `@Async` & Actuator](./02-redis-caching-async-and-scheduling.md) | `@Cacheable`/`@CacheEvict`, Redis serialization & TTL, `@Async` thread pools, `@Scheduled`, Actuator | *"Why does default `@Async` use `SimpleAsyncTaskExecutor` (which spawns unbounded threads!) unless you configure a `ThreadPoolTaskExecutor`?"* |

