# 🗄️ Module 04: JPA, Hibernate & Transactions (High Interview Hotspot)

> Almost every Java backend interview grills **Hibernate Entity Lifecycle**, **Lazy vs Eager Loading**, **The N+1 Query Problem**, and **`@Transactional` Proxy/Rollback/Locking traps.**

---

## 🗺️ Module Structure

| Document | Focus | Key Question |
|---|---|---|
| [01 — JDBC, HikariCP & JPA Entity Lifecycle](./01-jdbc-vs-jpa-entity-lifecycle.md) | HikariCP connection pool, JPA vs Hibernate, 4 Entity States, Dirty Checking, L1 Cache | *"How does Hibernate save changes to a Managed entity even without calling `repository.save()`?"* |
| [02 — Relationships, Lazy Loading & N+1 Problem](./02-relationships-lazy-loading-and-n-plus-1.md) | `@OneToMany`/`@ManyToOne`, `LAZY` vs `EAGER`, `LazyInitializationException`, **N+1 Fixes** | *"Why did fetching 50 Orders fire 51 SQL queries, and how do `JOIN FETCH` and `@EntityGraph` fix it?"* |
| [03 — `@Transactional` Internals & Locking](./03-transactional-internals-and-locking.md) | Proxy rollback rules, `rollbackFor`, Propagation, HTTP-in-txn outage, `@Version` vs Pessimistic Lock | *"Why didn't `@Transactional` roll back when my method threw a checked `IOException`?"* |

