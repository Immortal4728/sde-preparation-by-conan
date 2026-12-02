# 03 — `@Transactional` Internals, Rollback Rules & Locking

---

## 1. Rollback Rules & Common `@Transactional` Traps

1. **Checked vs. Unchecked Rollback Trap:**
   By default, `@Transactional` **ONLY rolls back on Unchecked (`RuntimeException` / `Error`)**! If your method throws a **Checked Exception** (`IOException`, `SQLException`), Spring **COMMITS** the half-done transaction unless you write **`@Transactional(rollbackFor = Exception.class)`**!
2. **Swallowing Exceptions:** Catching a `RuntimeException` inside the `@Transactional` method and returning normally prevents the proxy from seeing the exception $\rightarrow$ Spring commits!
3. **Self-Invocation Bypass:** Calling `this.txMethod()` bypasses the Spring AOP proxy completely!
4. **Slow External HTTP Calls Inside `@Transactional`:** Calling Stripe/Email HTTP APIs (`2 seconds`) inside `@Transactional` holds a **HikariCP connection** (pool size 10!) idle for 2 seconds—crashing the entire app under 10 concurrent checkouts! Keep DB transactions short and pure!
5. **`@Transactional(readOnly = true)`:** For read services—skips Hibernate dirty-checking snapshot overhead and allows routing to Read Replicas!

---

## 2. Propagation Levels (`REQUIRED` vs `REQUIRES_NEW`)

- **`REQUIRED` (Default):** Joins the caller's existing transaction if one exists; otherwise creates a new one. *(Trap: If inner method throws and outer catches it, the shared transaction is STILL marked `rollback-only` and crashes on outer commit!)*
- **`REQUIRES_NEW`:** Suspends caller's transaction and opens a **completely independent** transaction (e.g., saving an Audit Log row even if the main business transaction rolls back!).

---

## 3. Optimistic vs. Pessimistic Locking in JPA

- **Optimistic (`@Version`):** Add `@Version private Long version;` to Entity. Concurrent stale updates throw `ObjectOptimisticLockingFailureException` (low contention, zero DB locks held).
- **Pessimistic (`@Lock(LockModeType.PESSIMISTIC_WRITE)`):** Translates to SQL **`SELECT ... FOR UPDATE`** (high contention like Seat Booking / Inventory decrement!).

---

## 🏆 Mastery Criteria

- [ ] State what exceptions trigger `@Transactional` rollback by default and how to include checked exceptions.
- [ ] Explain why external HTTP calls must stay outside `@Transactional`.
- [ ] Contrast `REQUIRED` vs `REQUIRES_NEW` and `@Version` vs `PESSIMISTIC_WRITE`.

---

**Next:** [Module 05 — Security, JWT & OAuth 2.0](../05-security-jwt-and-oauth2/README.md)

