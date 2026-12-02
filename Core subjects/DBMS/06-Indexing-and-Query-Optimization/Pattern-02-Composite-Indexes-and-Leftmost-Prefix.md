# Pattern 2: Composite Indexes & Leftmost Prefix

> Putting 3 columns in an index in the wrong order makes it useless for half your queries. Master the **Leftmost Prefix Rule** and **Equality-Before-Range** rule.

---

## 🔍 Beginner Audit: Why Did My Index on `(A, B, C)` Get Ignored?

Suppose you create `CREATE INDEX idx_abc ON orders(user_id, status, created_at);` and run:
```sql
SELECT * FROM orders WHERE status = 'PAID';
```
- ❌ **Full Table Scan!** Why? Because the B+Tree is sorted **first** by `user_id`, then by `status`, then by `created_at`—just like a phone book sorted by `(LastName, FirstName)`.
- If you only know someone's `FirstName` (`status = 'PAID'`) without knowing their `LastName` (`user_id`), the phone book's alphabetical order cannot help you!

---

## Core Technical Intuition — Leftmost Prefix & Equality-First

Core mental model:

> **"A Composite Index `(A, B, C)` accelerates `(A)`, `(A, B)`, and `(A, B, C)`. The moment you skip a column OR hit a range (`>`, `<`, `BETWEEN`), index sorting for columns to the right stops!"**

```text
Sorted Phone Book Order for INDEX(A, B, C):
(1, 'PAID',  2026-01-01)
(1, 'PAID',  2026-01-05)
(1, 'SHIP',  2026-01-02)
(2, 'PAID',  2026-01-01)

1. WHERE A = 1 AND B = 'PAID' AND C > '2026-01-02'  ──► ✅ Uses A, B, AND C!
2. WHERE A = 1 AND C > '2026-01-02'                 ──► ⚠️ Uses A ONLY (B skipped, C not contiguous!)
3. WHERE B = 'PAID'                                 ──► ❌ Uses NOTHING (A skipped!)
4. WHERE A > 1 AND B = 'PAID'                       ──► ⚠️ Uses A ONLY (Range on A breaks B sort!)
```

### The Golden Column Ordering Rule: **Equality $\rightarrow$ Sort (`ORDER BY`) / Range**
Always put **Equality (`=`)** columns **first**, and **Range (`>`, `<`, `BETWEEN`)** or **`ORDER BY`** columns **last**!

---

## 🛠️ Standard SQL Templates

### 1. Ordering Columns Correctly for a Real Query
```sql
-- Query: Find a user's recent paid orders after a date, sorted newest first
SELECT id, total FROM orders
WHERE user_id = 42 AND status = 'PAID' AND created_at >= '2026-01-01'
ORDER BY created_at DESC;

-- ✅ Optimal Composite Index: Equalities (user_id, status) FIRST, Range/Sort (created_at) LAST!
CREATE INDEX idx_orders_user_status_date
ON orders(user_id, status, created_at DESC);
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Given `INDEX(country, age, salary)`:

| Query `WHERE` Clause | Columns Used by Index | Why? |
|----------------------|-----------------------|------|
| `country = 'IN' AND age = 25 AND salary > 50000` | `country, age, salary` (All 3) | Prefix matches with equality on first two, range on last. |
| `age = 25 AND country = 'IN'` | `country, age` (Both!) | Query Optimizer reorders `AND` conditions! Prefix `country` IS present. |
| `country = 'IN' AND age > 20 AND salary = 50000` | `country, age` (**NOT `salary`!**) | Range `>` on `age` means `salary` values are no longer globally sorted inside `country = 'IN'`. |
| `age = 25 AND salary = 50000` | **None!** | Leftmost column `country` is missing. |

---

## 💡 Conceptual Depth Progression

```text
Single-Column Index Limits
        ↓
Multi-Column Sorting (Phone Book Analogy)
        ↓
Leftmost Prefix Rule ((A), (A,B), (A,B,C))
        ↓
AND Commutativity (B=1 AND A=2 still uses (A,B)!)
        ↓
Range Query Stops Right-Side Index Usage
        ↓
Index-Only Sort (Avoiding Filesort via ORDER BY alignment)
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Situation | Decision | Why? |
|-----------|----------|------|
| **Already have `INDEX(a, b)`. Should I also create `INDEX(a)`?** | **No — delete `INDEX(a)`!** | `INDEX(a, b)` already serves every `(a)` query via Leftmost Prefix. |
| **Query needs `WHERE a = 1` AND another query needs `WHERE b = 2`** | **Need `INDEX(a, b)` AND `INDEX(b)`** | Leftmost prefix of `(a, b)` covers `a`, not `b` alone. |
| **`WHERE a = 1 OR b = 2`** | **B-Tree `(a, b)` often fails `OR`!** | Needs separate indexes on `a` and `b` (Index Merge / `UNION ALL`). |

---

## 📊 Difficulty Distribution

| Depth Tier | Count |
|------------|-------|
| **Foundation** | 2 |
| **Core** | 4 |
| **Advanced** | 2 |
| **Interview Recognition (Pattern Hidden)** | 2 |
| **Total** | **10** |

---

## 🎯 Question Progression (Curated 10-Question Set)

### 1. Foundation (2 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 1 | Given `INDEX(a, b, c)`, which of `WHERE a=1`, `WHERE b=2`, `WHERE a=1 AND c=3` use the index fully? | Leftmost Prefix | Tracing prefix contiguity. |
| 2 | Does `WHERE b = 2 AND a = 1` use `INDEX(a, b)`? | Optimizer | `AND` is commutative; optimizer matches `(a, b)`. |

### 2. Core (4 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 3 | You frequently run `WHERE tenant_id = ? AND created_at > ?`. Should the index be `(created_at, tenant_id)` or `(tenant_id, created_at)`? | Column Order | Equality first, range second! |
| 4 | Why does `CREATE INDEX idx1 ON t(a)` + `CREATE INDEX idx2 ON t(a, b)` waste write throughput? | Redundant Index | `idx2` already covers `idx1`. |
| 5 | Query: `WHERE category = 'Books' ORDER BY price DESC LIMIT 20`. Design the index that avoids sorting in memory (`Filesort`). | Index Sort | `INDEX(category, price DESC)`. |
| 6 | Query: `WHERE status = 'OPEN' AND priority > 3 ORDER BY created_at`. Can one index satisfy `WHERE` AND avoid sorting? | Trade-off | No! `priority > 3` is a range, stopping `created_at` sort alignment. |

### 3. Advanced (2 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 7 | Given `WHERE a IN (1, 2) AND b = 5`, how can `(a, b)` behave differently across MySQL vs Postgres? | Engine Nuance | `IN` acts as multiple equality probes (`Index Range Scan` / Bitmap scan) rather than one continuous range. |
| 8 | Why does `WHERE user_id = 10 OR email = 'a@b.com'` ignore `INDEX(user_id, email)`? How do you rewrite it? | `OR` Trap | Rewrite with `UNION ALL` (if disjoint) + separate indexes on `user_id` and `email`. |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | Your team indexed `(created_at, user_id)` because `created_at` is filtered on almost every dashboard. Yet `WHERE user_id = 99 AND created_at >= '2026-11-01'` scans 500,000 rows! Why? | Medium | Range `created_at >= ...` came first in the index, forcing the DB to scan every user's rows since Nov 1! Flip to `(user_id, created_at)`. |
| 10 | Look at `SHOW INDEX FROM orders`: you see `(user_id)`, `(user_id, status)`, and `(user_id, status, created_at)`. What should you delete immediately? | Easy | Delete `(user_id)` and `(user_id, status)`—both are redundant prefixes of `(user_id, status, created_at)`. |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** Equality (`user_id = 99`) narrows the B+Tree to 1 user immediately; putting range (`created_at >= ...`) first scans all users' recent dates.
- **Scenario 10:** Keep only `(user_id, status, created_at)` unless a specific narrow workload proves otherwise.
</details>

---

## 🏆 Mastery Criteria

- [ ] Predict which columns of `INDEX(a, b, c)` are utilized for any `WHERE` + `ORDER BY` combo.
- [ ] Apply the **Equality-First, Range/Sort-Last** rule automatically.
- [ ] Spot and remove redundant prefix indexes.

---

## ➡️ Next Step

Move to **[Pattern 03: Covering Indexes, `EXPLAIN` & SARGable Queries](./Pattern-03-Covering-Indexes-EXPLAIN-and-SARGable-Queries.md)** to learn how to diagnose slow queries with `EXPLAIN` and eliminate index-killing SQL mistakes!

