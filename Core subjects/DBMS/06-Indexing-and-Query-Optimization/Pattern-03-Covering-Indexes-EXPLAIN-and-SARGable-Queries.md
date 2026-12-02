# Pattern 3: Covering Indexes, `EXPLAIN` & SARGable Queries

> Even a perfect index won't save you if your `WHERE` clause wraps the column in a function, uses a leading `%` wildcard, or forces the engine back to the table heap unnecessarily.

---

## 🔍 Beginner Audit: Why Is My Indexed Column Doing a Full Table Scan?

Look at these two queries on an indexed `created_at` column:
- ❌ **Non-SARGable (Full Table Scan!):**
  ```sql
  SELECT * FROM orders WHERE YEAR(created_at) = 2026;
  ```
  *Why?* The B+Tree stores raw timestamps (`2026-03-15 10:00:00`), NOT `YEAR(created_at)`. The engine must compute `YEAR(...)` on **every single row**!
- ✅ **SARGable (Index Range Scan!):**
  ```sql
  SELECT * FROM orders
  WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01';
  ```
  Keep the indexed column **naked (unwrapped)** on one side!

---

## Core Technical Intuition — SARGability, Covering Indexes & `EXPLAIN`

Core mental model:

> **"1. Keep indexed columns naked in `WHERE`. 2. Put all `SELECT` columns inside the index (`Covering`) to eliminate table lookups. 3. Verify with `EXPLAIN ANALYZE`."**

```text
Standard Index Lookup:        Index Tree ──► PK/TID ──► Table Heap (Random I/O!)
Covering Index (Index Only):  Index Tree ──► Done!  (Zero Table Heap access!)
```

### The 5 Index Killers (Non-SARGable Patterns)
1. **Functions on indexed columns:** `LOWER(email) = 'a@b.com'`, `YEAR(dt) = 2026`.
2. **Math on indexed columns:** `WHERE price * 1.1 > 100` (Rewrite: `WHERE price > 100 / 1.1`).
3. **Leading wildcard in `LIKE`:** `WHERE name LIKE '%ali'` (B+Tree sorts left-to-right; `'ali%'` uses index, `'%ali'` scans everything!).
4. **Implicit Type Mismatch:** `WHERE phone = 9876543210` when `phone` is `VARCHAR` (forces string-to-number cast on every row!).
5. **Offset Pagination at Scale:** `OFFSET 500000 LIMIT 20` scans and discards 500,000 rows (Fix: **Keyset/Cursor Pagination** `WHERE id > last_seen_id LIMIT 20`).

---

## 🛠️ Standard SQL Templates

### 1. Covering Index (`INCLUDE` in Postgres / Composite in MySQL)
```sql
-- Query: SELECT total_amount, status FROM orders WHERE user_id = 42;

-- Postgres (INCLUDE keeps payload at leaf only, not branch nodes!):
CREATE INDEX idx_orders_user_covering
ON orders(user_id) INCLUDE (total_amount, status);

-- MySQL equivalent:
CREATE INDEX idx_orders_user_covering
ON orders(user_id, total_amount, status);
```

### 2. Cursor / Keyset Pagination (Replacing Slow `OFFSET`)
```sql
-- ❌ Slow at page 10,000:
SELECT id, created_at FROM posts ORDER BY id LIMIT 20 OFFSET 200000;

-- ✅ O(log N) Instant at page 10,000:
SELECT id, created_at FROM posts
WHERE id > 200000
ORDER BY id ASC
LIMIT 20;
```

### 3. Reading `EXPLAIN ANALYZE` Output (What to Watch)
```sql
EXPLAIN ANALYZE
SELECT email FROM users WHERE username = 'conan';
```
Look for these signals:
- **Good:** `Index Only Scan` (Covering!), `Index Scan`, `Index Seek`, low `rows` scanned.
- **Red Flags:** `Seq Scan` / `type = ALL` (Full Table Scan), `Using filesort` (in-memory/disk sort), `Using temporary`, huge gap between `rows` estimated vs actual.

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Auditing 4 real queries for SARGability (`users(id PK, email VARCHAR, age INT, created_at TIMESTAMP)`):

| Query | Uses Index? | Why? / Fix |
|-------|-------------|------------|
| `WHERE email LIKE 'rahul%'` | ✅ **Yes** | Prefix is fixed (`'rahul...'`); B+Tree jumps right to `'rahul'`. |
| `WHERE email LIKE '%@gmail.com'` | ❌ **No** | Leading `%` breaks alphabetical prefix search (use inverted string or trigram/full-text index). |
| `WHERE age + 5 > 30` | ❌ **No** | Math wraps `age`. Rewrite: `WHERE age > 25`. |
| `WHERE email = 12345` | ❌ **No** | `email` is `VARCHAR`, `12345` is `INT`; implicit cast kills index! Rewrite: `'12345'`. |

---

## 💡 Conceptual Depth Progression

```text
SARGable vs Non-SARGable Predicates
        ↓
5 Index Killers (Functions, Math, Leading %, Type Cast, OR)
        ↓
Covering Indexes (Index-Only Scan)
        ↓
Reading EXPLAIN / EXPLAIN ANALYZE (Seq Scan vs Index Scan vs Filesort)
        ↓
OFFSET vs Keyset/Cursor Pagination
        ↓
N+1 Query Problem (ORM/Backend Impact)
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Scenario | Fix | Why? |
|----------|-----|------|
| **Need `SELECT *` on a large table** | Avoid `SELECT *` in hot paths! | `SELECT *` prevents **Covering Index** (`Index Only Scan`) and increases network/memory I/O. |
| **Case-insensitive search (`LOWER(email)`)** | **Expression / Functional Index** `CREATE INDEX ON users(LOWER(email))` | Standard index on `email` won't match `LOWER(email)`. |
| **Infinite scroll / deep pagination** | **Keyset Pagination** (`WHERE (created_at, id) < (?, ?)`) | `OFFSET` scales linearly $O(\text{offset})$ and breaks when new rows shift pages. |

---

## 📊 Difficulty Distribution

| Depth Tier | Count |
|------------|-------|
| **Foundation** | 3 |
| **Core** | 3 |
| **Advanced** | 2 |
| **Interview Recognition (Pattern Hidden)** | 2 |
| **Total** | **10** |

---

## 🎯 Question Progression (Curated 10-Question Set)

### 1. Foundation (3 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 1 | Rewrite `WHERE YEAR(order_date) = 2025` to be SARGable. | SARGability | `order_date >= '2025-01-01' AND order_date < '2026-01-01'`. |
| 2 | Why does `LIKE 'abc%'` use a B-Tree index while `LIKE '%abc'` does not? | Prefix Sorting | Tree traversal needs known leading characters. |
| 3 | What is a **Covering Index**, and why does `EXPLAIN` show `Index Only Scan` / `Using index`? | Performance | Query satisfies `SELECT` + `WHERE` entirely inside index leaf pages. |

### 2. Core (3 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 4 | Explain why `SELECT *` breaks Covering Index optimization and wastes RAM. | Best Practices | Forces table heap lookups for unindexed columns. |
| 5 | Page 1 of your feed loads in 5ms, but Page 5,000 takes 4 seconds (`OFFSET 100000 LIMIT 20`). Fix it. | Keyset Pagination | Track last seen `(created_at, id)` and filter `WHERE id < last_id LIMIT 20`. |
| 6 | Your `EXPLAIN` output says `type: ALL`, `Extra: Using filesort`. What does each mean? | `EXPLAIN` Reading | Full table scan (`ALL`) + explicit sort because index didn't match `ORDER BY`. |

### 3. Advanced (2 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 7 | You want fast case-insensitive email lookup without changing queries from `WHERE LOWER(email) = ?`. How? | Functional Index | `CREATE UNIQUE INDEX idx_email_lower ON users(LOWER(email))` (or `CITEXT` in Postgres). |
| 8 | What is the **N+1 Query Problem** when an app/ORM loads 100 orders and their customers, and how do you fix it in SQL? | Backend + SQL | 1 query for 100 orders + 100 queries for users $\rightarrow$ fix with `JOIN` or `WHERE id IN (...)`. |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | A `user_id` column is `VARCHAR(36)` and indexed. A Java dev passes an `int` or unquoted number in SQL: `WHERE user_id = 10492`. The query takes 8 seconds on 5M rows! Why? | Medium | Implicit type conversion casts every `VARCHAR` row to numeric, disabling the index! |
| 10 | You created `INDEX(user_id)` and run `SELECT status FROM orders WHERE user_id = 5` 10,000 times/sec. `EXPLAIN` shows `Index Scan` (still hitting the heap 10k times/sec). How do you cut disk I/O in half? | Medium | Upgrade to Covering Index `INDEX(user_id) INCLUDE (status)` for `Index Only Scan`. |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** Fix parameter binding to pass a `String` (`'10492'`) so the index type matches cleanly.
- **Scenario 10:** Add `status` to the index leaf so the engine never needs to visit the main table heap.
</details>

---

## 🏆 Mastery Criteria

- [ ] Spot all 5 non-SARGable patterns on sight and rewrite them.
- [ ] Design Covering Indexes and explain `Index Only Scan`.
- [ ] Replace `OFFSET` pagination with Keyset pagination and read `EXPLAIN ANALYZE` red flags.

---

## ➡️ Next Step

Move to **[Section 07: Transactions, ACID & Concurrency](../07-Transactions-ACID-and-Concurrency/README.md)** to master how databases survive crashes and 10,000 simultaneous writes without corrupting money or inventory!

