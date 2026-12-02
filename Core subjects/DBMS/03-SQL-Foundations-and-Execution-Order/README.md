# ⚙️ SQL Foundations & Execution Order — Patterns & Fundamentals

> You write SQL starting with `SELECT`, but the database engine executes `SELECT` almost LAST. Master the true execution order and 90% of SQL bugs vanish instantly.

---

## 📖 Essential Vocabulary (Read First!)

| Clause | Execution Step | Purpose | Can Use `SELECT` Alias? |
|--------|---------------|---------|-------------------------|
| `FROM` / `JOIN` | **1** | Pick & combine source tables | ❌ No |
| `WHERE` | **2** | Filter **individual rows** before grouping | ❌ No |
| `GROUP BY` | **3** | Collapse rows into buckets | ❌ No (Postgres allows in `ORDER BY`, not `WHERE`) |
| `HAVING` | **4** | Filter **entire groups** after aggregation | ❌ No |
| `SELECT` | **5** | Compute expressions, aggregates & Window Functions | *(Defines aliases here!)* |
| `DISTINCT` | **6** | Deduplicate final projected rows | ✅ Yes |
| `ORDER BY` | **7** | Sort final result set | ✅ Yes |
| `LIMIT` / `OFFSET` | **8** | Slice top N rows | ✅ Yes |

---

## 🧰 SQL Command Families & `DELETE` vs `TRUNCATE` vs `DROP`

### 1. Command Families
| Family | Meaning | Commands |
|--------|---------|----------|
| **DDL** (Data Definition) | Defines/modifies table **structure** | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| **DML** (Data Manipulation) | Reads/modifies **row data** | `SELECT`, `INSERT`, `UPDATE`, `DELETE` |
| **TCL** (Transaction Control) | Controls **transactions** | `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` |
| **DCL** (Data Control) | Controls **permissions** | `GRANT`, `REVOKE` |

### 2. `DELETE` vs `TRUNCATE` vs `DROP` (Classic Interview Question)
| Feature | `DELETE` | `TRUNCATE` | `DROP` |
|---------|----------|------------|--------|
| **Type** | DML | DDL | DDL |
| **Filter (`WHERE`)** | ✅ Yes (`DELETE FROM t WHERE id = 1`) | ❌ No (wipes **all** rows) | ❌ No (deletes entire table) |
| **Speed** | Slow (logs & deletes row-by-row) | Fast (deallocates data pages) | Instant (removes table metadata + data) |
| **Rollback?** | ✅ Yes | ⚠️ Postgres: Yes (in txn); MySQL: Implicit commit (No!) | ⚠️ Postgres: Yes; MySQL: No |
| **Identity / Auto-Increment** | Keeps counter | Resets counter (`RESTART IDENTITY` / MySQL reset) | Table gone |
| **Triggers** | Fires `ON DELETE` triggers | Does NOT fire row triggers | Table gone |

### 3. Views, Stored Procedures, Triggers & Cursors
- **Simple View:** Based on a single table with no `GROUP BY`, `DISTINCT`, or aggregates — usually **updatable**.
- **Complex View:** Involves `JOIN`s, `GROUP BY`, or aggregates — **read-only** virtual query (re-runs on every `SELECT`).
- **Materialized View:** Physically **stores** the query result on disk (instant reads, must be refreshed via `REFRESH MATERIALIZED VIEW`).
- **Stored Procedure:** Precompiled SQL + procedural logic saved inside the DB (reduces network round-trips, harder to version-control/scale vs app code).
- **Trigger:** Event-driven SQL block that auto-runs `BEFORE`/`AFTER` `INSERT`/`UPDATE`/`DELETE` (e.g., audit logging; avoid heavy business logic in triggers!).
- **Cursor:** Row-by-row pointer over a result set inside DB procedural code (slow—always prefer set-based SQL over cursors!).

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: SQL Logical Execution Order](./Pattern-01-SQL-Logical-Execution-Order.md) | Why aliases fail in `WHERE`, why `WHERE` beats `HAVING` | *"In what exact order does the DB engine process each clause of my query?"* |
| [Pattern 02: Filtering, NULLs & Conditional Logic](./Pattern-02-Filtering-Nulls-and-Conditional-Logic.md) | 3-valued logic (`TRUE/FALSE/UNKNOWN`), `COALESCE`, `CASE WHEN` | *"How does `NULL` silently break `!=`, `NOT IN`, and `COUNT`?"* |
| [Pattern 03: Grouping, `HAVING` & Aggregates](./Pattern-03-Grouping-Having-and-Aggregates.md) | `COUNT(*)` vs `COUNT(col)`, `GROUP BY` rules, conditional aggregation | *"How do I collapse rows into buckets and filter or pivot group metrics?"* |

