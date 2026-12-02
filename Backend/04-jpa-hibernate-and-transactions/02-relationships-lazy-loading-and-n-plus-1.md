# 02 — Relationships, Lazy Loading & The N+1 Query Problem

> The #1 Hibernate performance bug in real backends (and #1 ORM interview question): **The N+1 Query Problem.**

---

## 1. `FetchType.LAZY` vs. `FetchType.EAGER`

- **`LAZY`:** Loads child relation *only when actually accessed* (via a Hibernate proxy).
- **`EAGER`:** Immediately fetches child relation on parent query—can accidentally pull half your database!
- **Default JPA Trap:**
  - `@OneToMany` / `@ManyToMany` $\rightarrow$ **`LAZY`** by default.
  - `@ManyToOne` / `@OneToOne` $\rightarrow$ **`EAGER`** by default! **Explicitly set `@ManyToOne(fetch = FetchType.LAZY)` on everything!**
- **`LazyInitializationException`:** Accessing a `LAZY` collection *after* the `@Transactional` method exited (when the Hibernate Session closed, e.g., inside a Controller!) throws `LazyInitializationException`. **Fix:** Fetch needed data inside the `@Transactional` Service and map to a **DTO** before returning!

---

## 2. The N+1 Query Problem & How to Fix It

Suppose you run `List<Order> orders = orderRepo.findAll();` (returns `N = 100` orders), then inside a loop read `order.getItems().size()`:
1. **1 query:** `SELECT * FROM orders;`
2. **N queries (100 separate SQL round-trips!):** `SELECT * FROM order_items WHERE order_id = ?` fired 100 times!
Total = **$1 + N = 101$ SQL queries**!

### The 3 Clean Fixes
1. **JPQL `JOIN FETCH`:** `SELECT o FROM Order o JOIN FETCH o.items` (fetches parent + children in **1 `JOIN` query**!).
2. **`@EntityGraph(attributePaths = {"items"})`** on Spring Data Repository method (clean declarative `LEFT OUTER JOIN` without writing JPQL!).
3. **DTO Projection / `@BatchSize(size = 50)`:** Combine `Pageable` pagination safely (Warning: using `JOIN FETCH` on a `@OneToMany` collection *together with* `Pageable` causes Hibernate to load **ALL rows into RAM** and paginate in memory—always use `@BatchSize` or 2-step ID pagination when paginating collections!).

---

## 🏆 Mastery Criteria

- [ ] State the default FetchTypes (`@OneToMany` = LAZY, `@ManyToOne` = EAGER) and why EAGER hurts.
- [ ] Explain `LazyInitializationException` and why mapping to DTOs inside `@Transactional` fixes it.
- [ ] Diagnose an N+1 query in SQL logs and fix it via `JOIN FETCH`, `@EntityGraph`, or `@BatchSize` (knowing the `JOIN FETCH + Pageable` in-memory pagination trap!).

---

**Next:** [03 — `@Transactional` Internals & Locking](./03-transactional-internals-and-locking.md)

