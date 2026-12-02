# 02 — Spring Boot Auto-Configuration & Spring AOP Proxies

---

## 1. How Spring Boot Auto-Configuration Works

`@SpringBootApplication` combines three annotations:
1. `@SpringBootConfiguration` (marks main class as config)
2. `@ComponentScan` (scans current package and all sub-packages for `@Service`, `@Controller`, etc.)
3. **`@EnableAutoConfiguration`** (inspects classpath + `@ConditionalOnClass` / `@ConditionalOnMissingBean` — e.g., sees Postgres JDBC driver + HikariCP on classpath $\rightarrow$ auto-configures `DataSource` unless you define your own!).

- **Profiles (`application-dev.yml`, `application-prod.yml`):** Switch DB URLs, log levels, or mock beans cleanly via `spring.profiles.active=prod` and `@Profile("dev")`.

---

## 2. Spring AOP & The Self-Invocation Proxy Trap (Critical Interview Question!)

Spring implements `@Transactional`, `@Async`, `@Cacheable`, and `@PreAuthorize` by wrapping your Bean inside a **Dynamic Proxy** (CGLIB subclass by default in Spring Boot):

```text
External Caller ──► [ Spring AOP Proxy ] ──(Opens Txn / Checks Cache)──► [ Real UserService ]
```

### The #1 Spring Proxy Bug: Self-Invocation!
```java
@Service
public class OrderService {
    public void processBatch() {
        this.saveOneOrder(); // ❌ Calls `this` directly, BYPASSING the Spring Proxy!
    }

    @Transactional           // ❌ IGNORED when called via `this.saveOneOrder()`!
    public void saveOneOrder() { ... }
}
```
- **Why?** Inside `processBatch()`, `this` points to the **raw target object**, NOT the outer proxy wrapper!
- **Fix:** Move `saveOneOrder()` into a **separate Bean** (`OrderWriterService`) and inject it via constructor! *(Also note: `@Transactional` only intercepts `public` methods through the proxy).*

---

## 🏆 Mastery Criteria

- [ ] Explain what `@SpringBootApplication` bundles and how `@ConditionalOnMissingBean` works.
- [ ] Draw the Spring AOP Proxy diagram and explain why `this.annotatedMethod()` bypasses `@Transactional` / `@Async` / `@Cacheable`.

---

**Next:** [Module 03 — REST APIs, Validation & Error Handling](../03-rest-apis-validation-and-error-handling/README.md)

