# 02 — Redis Caching, `@Async`, Scheduling & Actuator

---

## 1. Spring Caching + Redis (`@Cacheable` / `@CacheEvict`)

```java
@Cacheable(value = "products", key = "#id", unless = "#result == null")
public ProductDto getProduct(Long id) { ... }

@CacheEvict(value = "products", key = "#id")
public void updateProduct(Long id, UpdateReq req) { ... }
```
- **Remember Proxy Rule:** Calling `this.getProduct(id)` inside the same class bypasses `@Cacheable`!
- **Always Set TTL:** Configure default Redis entry TTL (e.g., 10 min) and serialize DTOs cleanly as JSON—never leave unbounded keys without expiry!

---

## 2. `@Async` & Custom Thread Pools

Adding `@EnableAsync` + `@Async` runs a method in a background thread (returning `void` or `CompletableFuture<T>`):
- **CRITICAL TRAP:** Spring's default `SimpleAsyncTaskExecutor` **creates a brand-new thread per task with no pool limit** (or small defaults in Boot—always define a bounded **`ThreadPoolTaskExecutor`** bean with `corePoolSize`, `maxPoolSize`, `queueCapacity`, and a `CallerRunsPolicy` rejection handler)!
- **`@Scheduled(fixedDelay = ...)`:** Runs periodic cron/cleanup tasks. *(Warning: in multi-instance clusters, use **ShedLock** or a distributed lock so 4 pods don't run the same cron simultaneously!).*

---

## 3. Spring Boot Actuator

Production observability out-of-the-box:
- `/actuator/health` (liveness/readiness probes for Kubernetes/Load Balancers checking DB & Redis connectivity)
- `/actuator/metrics` & `/actuator/prometheus` (JVM memory, HikariCP active connections, HTTP latency histograms)

---

## 🏆 Mastery Criteria

- [ ] Explain `@Cacheable` vs `@CacheEvict` and why TTL + DTO JSON serialization matter in Redis.
- [ ] Configure a bounded `ThreadPoolTaskExecutor` for `@Async` and explain `ShedLock` for clustered `@Scheduled` jobs.

---

**Next:** [Module 07 — Microservices & Event-Driven Kafka](../07-microservices-and-messaging/README.md)

