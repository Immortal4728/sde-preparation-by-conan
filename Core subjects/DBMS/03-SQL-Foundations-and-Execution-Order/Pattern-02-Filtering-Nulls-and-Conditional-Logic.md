# Pattern 2: Filtering, NULLs & Conditional Logic

> In SQL, `NULL` does not mean `0` or `""` — it means **UNKNOWN**. Treating `NULL` like a normal value is the #1 silent logic bug in SQL interviews.

---

## 🔍 Beginner Audit: The `!=` and `NOT IN` Silent Trap

Suppose `customers` has rows with `referee_id = 1`, `referee_id = 2`, and `referee_id = NULL`. You want all customers **not** referred by `2`:

- ❌ **Wrong (`WHERE referee_id != 2`):** Drops all rows where `referee_id` is `NULL`! Because `NULL != 2` evaluates to `UNKNOWN`, and `WHERE` only keeps `TRUE`.
- ❌ **Catastrophic (`WHERE id NOT IN (SELECT manager_id FROM emp)`):** If the subquery returns **even a single `NULL`**, the entire `NOT IN` returns **0 rows**!
- ✅ **Correct:** Explicitly handle `NULL` using `IS NULL`, `IS NOT NULL`, `COALESCE()`, or `NOT EXISTS`.

---

## Core Technical Intuition — Three-Valued Logic (`TRUE`, `FALSE`, `UNKNOWN`)

Core mental model:

> **"Any comparison (`=`, `!=`, `<`, `>`) against `NULL` yields `UNKNOWN` — never `TRUE`."**

```text
TRUE    AND UNKNOWN  ──► UNKNOWN (Row dropped by WHERE!)
FALSE   AND UNKNOWN  ──► FALSE
TRUE    OR  UNKNOWN  ──► TRUE
FALSE   OR  UNKNOWN  ──► UNKNOWN (Row dropped by WHERE!)
NOT (UNKNOWN)        ──► UNKNOWN

Why `x NOT IN (1, NULL)` returns NOTHING:
   x NOT IN (1, NULL)  ≡  (x != 1) AND (x != NULL)
                       ≡  (x != 1) AND UNKNOWN
                       ≡  UNKNOWN (NEVER TRUE!)
```

---

## 🛠️ Standard SQL Templates

### 1. Safe `NULL` Filtering & Fallback (`COALESCE`)
```sql
-- Safe inequality check including NULLs
SELECT name FROM customer
WHERE referee_id != 2 OR referee_id IS NULL;

-- Or using COALESCE (returns first non-NULL argument)
SELECT name FROM customer
WHERE COALESCE(referee_id, -1) != 2;
```

### 2. Conditional Transformation (`CASE WHEN`)
```sql
SELECT id,
       CASE
           WHEN salary >= 100000 THEN 'High'
           WHEN salary >= 50000  THEN 'Medium'
           ELSE 'Low'
       END AS salary_band
FROM employees;
```

### 3. `NULLIF(a, b)` — Preventing Division by Zero
```sql
-- Returns NULL instead of crashing if total_views = 0
SELECT clicks * 100.0 / NULLIF(total_views, 0) AS ctr_percent
FROM ads;
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Tracing `x NOT IN (2, NULL)` vs `NOT EXISTS` when `x = 5`:

| Expression | Step-by-step Evaluation | Final Result | Row Returned? |
|------------|--------------------------|--------------|---------------|
| `5 NOT IN (2, NULL)` | `(5 != 2) AND (5 != NULL)` $\rightarrow$ `TRUE AND UNKNOWN` | `UNKNOWN` | ❌ **NO!** |
| `NOT EXISTS (SELECT 1 FROM t WHERE t.val = 5)` | Subquery checks `2 = 5` (`FALSE`) and `NULL = 5` (`UNKNOWN`) $\rightarrow$ 0 rows returned $\rightarrow$ `NOT EXISTS` is `TRUE` | `TRUE` | ✅ **YES!** |

---

## 💡 Conceptual Depth Progression

```text
NULL = Unknown (Three-Valued Logic)
        ↓
IS NULL / IS NOT NULL (Never `= NULL`)
        ↓
COALESCE & NULLIF
        ↓
NOT IN vs NOT EXISTS (The NULL Bomb)
        ↓
CASE WHEN Conditional Pivoting
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Construct | Trap / Behavior | Safe Alternative |
|-----------|-----------------|------------------|
| `col = NULL` | Always evaluates to `UNKNOWN` (returns 0 rows). | `col IS NULL` |
| `NOT IN (subquery)` | Returns **0 rows** if subquery has any `NULL`. | `NOT EXISTS (...)` or filter `WHERE subcol IS NOT NULL` |
| `a / b` when `b = 0` | Crashes query with `Division by zero`. | `a / NULLIF(b, 0)` |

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
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 1 | Find Customer Referee | <a href="https://leetcode.com/problems/find-customer-referee/" target="_blank">LeetCode 584</a> | Classic `!=` + `IS NULL` trap. |
| 2 | Triangle Judgement | <a href="https://leetcode.com/problems/triangle-judgement/" target="_blank">LeetCode 610</a> | `CASE WHEN` boolean evaluation. |
| 3 | Swap Salary | <a href="https://leetcode.com/problems/swap-salary/" target="_blank">LeetCode 627</a> | Single-pass `UPDATE` using `CASE WHEN`. |

### 2. Core (3 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 4 | Employee Bonus | <a href="https://leetcode.com/problems/employee-bonus/" target="_blank">LeetCode 577</a> | `LEFT JOIN` producing `NULL`s + `< 1000 OR IS NULL`. |
| 5 | Customers Who Never Order | <a href="https://leetcode.com/problems/customers-who-never-order/" target="_blank">LeetCode 183</a> | Comparing `LEFT JOIN ... IS NULL` vs `NOT EXISTS` vs `NOT IN`. |
| 6 | Find Users With Valid E-Mails | <a href="https://leetcode.com/problems/find-users-with-valid-e-mails/" target="_blank">LeetCode 1517</a> | String & regex filtering. |

### 3. Advanced (2 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 7 | Count Salary Categories | <a href="https://leetcode.com/problems/count-salary-categories/" target="_blank">LeetCode 1907</a> | Ensuring zero-count `CASE` categories still appear in output. |
| 8 | Employees Whose Manager Left the Company | <a href="https://leetcode.com/problems/employees-whose-manager-left-the-company/" target="_blank">LeetCode 1978</a> | Why `NOT IN (SELECT employee_id ...)` works only if PK is non-null, whereas `NOT EXISTS` is always safe. |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | `SELECT * FROM orders WHERE customer_id NOT IN (SELECT id FROM blacklisted_users)` worked for months, then suddenly started returning 0 rows today. No code changed! What happened? | Medium | Spot that someone inserted a `NULL` `id` into `blacklisted_users`. |
| 10 | A report calculating `revenue / orders_count` crashed in production at midnight on Jan 1st. Why? | Easy | `orders_count` was `0` on a fresh day; fix with `NULLIF(orders_count, 0)`. |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** A `NULL` entered the subquery result set, turning `NOT IN` into `... AND (customer_id != NULL)` $\rightarrow$ `UNKNOWN`. Switch to `NOT EXISTS`.
- **Scenario 10:** `NULLIF(orders_count, 0)` turns `0` into `NULL`, so division yields `NULL` (or `COALESCE(..., 0)`) instead of crashing.
</details>

---

## 🏆 Mastery Criteria

- [ ] Explain SQL three-valued logic (`TRUE`, `FALSE`, `UNKNOWN`).
- [ ] Explain why `NOT IN` breaks with `NULL`s and always prefer `NOT EXISTS` for subqueries.
- [ ] Use `COALESCE`, `NULLIF`, and `CASE WHEN` cleanly.

---

## ➡️ Next Step

Move to **[Pattern 03: Grouping, `HAVING` & Aggregates](./Pattern-03-Grouping-Having-and-Aggregates.md)** to master bucketing rows, `COUNT(*)` vs `COUNT(col)` traps, and conditional aggregation!

