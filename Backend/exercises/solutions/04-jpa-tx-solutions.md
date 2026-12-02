# ✅ Solutions — 04 JPA & `@Transactional`

1. **3 Bugs:**
   - **Checked `IOException`:** `@Transactional` won't roll back `orderRepo.save(...)` by default unless `rollbackFor = Exception.class` is added (or throw an unchecked exception!).
   - **Slow HTTP call inside `@Transactional`:** Holding a HikariCP connection idle for 2.5s while calling Stripe starves the 10-connection pool and takes down the app! Move `stripeHttpClient` *outside* the DB transaction.
   - **Missing Idempotency / Stock Lock:** `inventoryOk()` + `save` needs atomic conditional DB update or `PESSIMISTIC_WRITE` (`FOR UPDATE`).
2. **Why `JOIN FETCH + Pageable` breaks:** SQL `LIMIT` applies to joined rows (`Order × Items`), not distinct `Order`s—so Hibernate loads **ALL 1,000,000 rows into JVM RAM** and paginates in memory (`OOM` risk!). **Fix:** Fetch page of `Order` IDs first (`Pageable`), then fetch `WHERE o.id IN :ids` with `JOIN FETCH` (or configure `@BatchSize`).

