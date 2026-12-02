# 01 — JDBC, HikariCP & JPA Entity Lifecycle

---

## 1. JDBC, HikariCP & ORM

- **JDBC:** Low-level Java API executing raw SQL (`Connection`, `PreparedStatement`, `ResultSet`). Fast & explicit, verbose boilerplate.
- **HikariCP:** Default Spring Boot **Connection Pool**—keeps a warm pool of DB TCP connections (default `maximum-pool-size = 10`!). Never open raw DB connections per request!
- **JPA vs. Hibernate:** **JPA** is the *specification* (interfaces/annotations: `@Entity`, `EntityManager`); **Hibernate** is the *implementation* (alongside Spring Data JPA generating `JpaRepository` boilerplate!).

---

## 2. The 4 JPA Entity States & Dirty Checking

```text
[ Transient ] ──persist()/save()──► [ Managed / Persistent ] ──close()/clear()──► [ Detached ]
  (plain new)                        (Tracked by L1 Cache!)                         (Not tracked)
                                              │
                                          remove() ──► [ Removed ]
```
- **First-Level Cache (Persistence Context):** Scoped per transaction/session. Calling `findById(1)` twice inside 1 `@Transactional` method hits the DB **only ONCE**!
- **Dirty Checking:** Because Hibernate tracks Managed entities inside the Persistence Context, changing `user.setEmail("new@x.com")` inside `@Transactional` **automatically generates an `UPDATE` SQL query on commit**—even if you never call `save()`!
- **Second-Level Cache (Optional):** Shared across sessions/transactions (rarely enabled blindly in microservices—prefer explicit **Redis** caching!).

---

## 🏆 Mastery Criteria

- [ ] Contrast JDBC vs JPA vs Hibernate vs Spring Data JPA, and explain HikariCP's role.
- [ ] Trace Transient $\rightarrow$ Managed $\rightarrow$ Detached $\rightarrow$ Removed and explain Dirty Checking + L1 Cache.

---

**Next:** [02 — Relationships, Lazy Loading & The N+1 Problem](./02-relationships-lazy-loading-and-n-plus-1.md)

