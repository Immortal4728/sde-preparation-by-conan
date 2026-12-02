# 01 — Unit & Integration Testing (JUnit 5, Mockito & Testcontainers)

---

## 1. The Testing Pyramid in Spring Boot

| Test Type | Annotation | What Runs? | Speed | Best For |
|---|---|---|---|---|
| **Pure Unit Test** | `@ExtendWith(MockitoExtension.class)` | **No Spring!** (`@Mock` + `@InjectMocks`) | **Milliseconds** | Service business rules, edge cases, pricing/validation logic |
| **Web Slice Test** | `@WebMvcTest(OrderController.class)` | Web layer + Validation + `ControllerAdvice` (`MockMvc` + `@MockitoBean` service) | ~1s | Testing HTTP status codes, JSON serialization, `@Valid` errors |
| **DB Slice Test** | `@DataJpaTest` | JPA + Repositories + real/container DB | ~2s | Verifying custom JPQL queries, N+1 count, constraints |
| **Full Integration** | `@SpringBootTest` + **Testcontainers** | Full Spring Boot context + real PostgreSQL/Redis Docker container! | ~5–10s | End-to-end API $\rightarrow$ DB $\rightarrow$ Cache flows |

### Why Testcontainers Beats H2 In-Memory DB
H2 silently accepts slightly different SQL syntax, indexing, and locking behavior than PostgreSQL/MySQL—**Testcontainers** spins up an identical disposable Postgres/Redis Docker container automatically during tests!

---

## 🏆 Mastery Criteria

- [ ] Contrast `@ExtendWith(MockitoExtension.class)`, `@WebMvcTest`, `@DataJpaTest`, and `@SpringBootTest`.
- [ ] Explain why Testcontainers catches real DB/SQL bugs that H2 hides.

---

**Next:** [02 — Redis Caching, `@Async` & Actuator](./02-redis-caching-async-and-scheduling.md)

