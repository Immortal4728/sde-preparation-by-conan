# 🎯 SDE-1 DBMS Interview Execution Guide

> **Knowing SQL syntax and ACID definitions is step one. Performing under a live 45-minute technical round is step two.**

---

## 1. The 3 Live Interview Scenarios (And How to Handle Each)

### Scenario A: Live SQL Query Problem
1. **Clarify the grain & edge cases (30 seconds):**
   - *"Can a column contain `NULL`s?"*
   - *"How should ties be handled? (`ROW_NUMBER` vs `DENSE_RANK`)"*
   - *"Should groups with 0 matches still appear with `0` (`LEFT JOIN`)?"*
2. **State the logical plan out loud before typing:**
   - *"First I'll aggregate daily revenue in a CTE, then apply `DENSE_RANK()` partitioned by category, and filter `rnk <= 3`."*
3. **Write cleanly with CTEs** (never write 3 levels of unreadable nested subqueries).
4. **Dry run mentally on 3 edge-case rows:** Empty table, `NULL` value, tied scores.

### Scenario B: Database Schema Design (e.g., Uber / E-Commerce / Library)
1. **Clarify scale & consistency needs:** *"Is this mostly reads (catalog) or critical writes (payments/bookings)?"*
2. **Draw entities + cardinalities (1:N, M:N)** cleanly.
3. **Call out 1–2 senior-level design catches automatically:**
   - *"I'll store `unit_price_at_purchase` on `order_items` so future catalog price edits don't corrupt old invoices."*
   - *"I'll add a composite index `(user_id, created_at DESC)` for the user order history API."*
   - *"I'll protect seat/stock updates with `SELECT ... FOR UPDATE` or an atomic `WHERE stock >= qty` check."*

### Scenario C: "This Query Is Slow / Deadlocking" Debugging
1. Walk through `EXPLAIN ANALYZE` $\rightarrow$ SARGability $\rightarrow$ Leftmost Prefix $\rightarrow$ Covering Index $\rightarrow$ N+1 Queries.
2. For Deadlocks/Race Conditions: trace the exact 2-transaction timeline (`t1, t2, t3`) to prove you understand *why* it breaks, then give the exact fix (`ORDER BY id ASC FOR UPDATE`, `@Version`, or `READ_COMMITTED` vs `REPEATABLE READ`).

---

## 2. Top 12 Rapid-Fire SDE-1 Questions (Must Answer in < 30 Seconds Each)

1. What is the exact logical execution order of SQL clauses (`FROM` $\rightarrow$ `LIMIT`)?
2. Why does `NOT IN (subquery)` silently return 0 rows when a `NULL` is inside the subquery?
3. What is the difference between `WHERE` and `HAVING`?
4. Why does `LEFT JOIN` + `WHERE right_table.col = 'x'` break the `LEFT JOIN`?
5. Difference between `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()`?
6. Difference between `UNION` and `UNION ALL`?
7. Difference between Clustered and Non-Clustered Index?
8. Given `INDEX(a, b, c)`, why does `WHERE a = 1 AND c = 3` only use `a`?
9. Why does `WHERE YEAR(created_at) = 2026` ignore the index on `created_at`?
10. What are Dirty Read, Non-Repeatable Read, and Phantom Read?
11. How does MVCC allow readers and writers not to block each other?
12. When do you choose Optimistic Locking (`version`) vs Pessimistic Locking (`FOR UPDATE`)?
13. What is the difference between `DELETE`, `TRUNCATE`, and `DROP` (and DDL vs DML vs TCL vs DCL)?

---

## 3. Practice Modes (Rotate Daily)

- **Mode 1 — Blank-Editor SQL Solve (30 min):** Pick 3 unlabeled LeetCode SQL problems across Sections 03–05. Solve with zero hints, then dry-run ties & `NULL`s.
- **Mode 2 — 15-Minute Schema Sketch:** Pick an app (Splitwise, BookMyShow, Instagram, URL Shortener). Write `CREATE TABLE` statements + PK/FK + Composite Indexes from scratch.
- **Mode 3 — Isolation & Index Audit:** Take any `Pattern-Hidden` scenario from Sections 06–08 and explain the timeline or `EXPLAIN` bottleneck out loud in under 2 minutes.

---

## 4. Quick Reference Card (Pre-Interview 5-Min Review)

- **Execution Order:** `FROM` $\rightarrow$ `WHERE` $\rightarrow$ `GROUP BY` $\rightarrow$ `HAVING` $\rightarrow$ `SELECT` $\rightarrow$ `DISTINCT` $\rightarrow$ `ORDER BY` $\rightarrow$ `LIMIT`
- **`NULL` Rules:** Use `IS NULL`, `COALESCE`, `NOT EXISTS` (avoid `NOT IN`), `COUNT(col)` after `LEFT JOIN`.
- **Index Rules:** B+Tree = $O(\log N)$ + ranges. Composite = **Equality first, Range/Sort last**. Never wrap indexed columns in functions!
- **Concurrency Rules:** Postgres default = `READ COMMITTED`; MySQL default = `REPEATABLE READ`. Prevent Lost Updates with atomic `UPDATE`, `FOR UPDATE`, or `@Version`. Prevent Deadlocks by locking IDs in **sorted order**.

