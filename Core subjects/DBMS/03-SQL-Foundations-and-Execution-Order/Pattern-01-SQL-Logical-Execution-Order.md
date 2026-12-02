# Pattern 1: SQL Logical Execution Order

> Write queries that match how the SQL engine actually pipelines data—eliminating alias errors, `WHERE` vs `HAVING` confusion, and wasted scans.

---

## 🔍 Beginner Audit: Why Does This Query Crash?

```sql
SELECT salary * 12 AS annual_salary
FROM employees
WHERE annual_salary > 100000; -- ❌ ERROR: column "annual_salary" does not exist!
```

- ❌ **Wrong Mental Model:** Thinking SQL executes top-to-bottom (`SELECT` first, then `WHERE`).
- ✅ **True Execution Order:** `FROM` (1) $\rightarrow$ `WHERE` (2) $\rightarrow$ `SELECT` (5). When `WHERE` runs at Step 2, the alias `annual_salary` **has not been created yet**!

---

## Core Technical Intuition — The 8-Step Pipeline

Core mental model:

> **"Read SQL from `FROM` downward, not from `SELECT` downward."**

```text
1. FROM / JOIN    ──► Load & combine tables
2. WHERE          ──► Drop rows early (before grouping!)
3. GROUP BY       ──► Bucket surviving rows
4. HAVING         ──► Drop entire buckets (using aggregates)
5. SELECT         ──► Compute columns, aggregates, Window Functions, & ALIASES
6. DISTINCT       ──► Remove duplicate output rows
7. ORDER BY       ──► Sort output (aliases NOW exist!)
8. LIMIT / OFFSET ──► Return final slice
```

### Why `WHERE` Always Beats `HAVING` for Row Filters
If you filter `department = 'IT'` in `WHERE`, the engine drops non-IT rows **before** grouping and sorting—cutting CPU and memory work dramatically. Putting `department = 'IT'` in `HAVING` groups the entire table first, then throws away non-IT groups at Step 4.

---

## 🛠️ Standard SQL Templates

### 1. Fixing the Alias Trap (Use Subquery/CTE or Repeat Expression)
```sql
-- Option A: Repeat expression in WHERE (keeps index usability if simple)
SELECT id, salary * 12 AS annual_salary
FROM employees
WHERE salary * 12 > 100000
ORDER BY annual_salary DESC; -- ✅ ORDER BY (Step 7) sees the alias from SELECT (Step 5)!

-- Option B: Wrap in a CTE for clean readability
WITH emp_comp AS (
    SELECT id, salary * 12 AS annual_salary
    FROM employees
)
SELECT * FROM emp_comp WHERE annual_salary > 100000;
```

### 2. Combining `WHERE` + `GROUP BY` + `HAVING` + `ORDER BY` + `LIMIT`
```sql
SELECT department_id, AVG(salary) AS avg_sal
FROM employees
WHERE is_active = TRUE           -- Step 2: Filter active employees FIRST
GROUP BY department_id           -- Step 3: Bucket by department
HAVING COUNT(*) >= 5             -- Step 4: Keep only departments with >= 5 active staff
ORDER BY avg_sal DESC            -- Step 7: Sort using SELECT alias
LIMIT 3;                         -- Step 8: Top 3 departments
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Tracing the query above on 4 rows (`(1, IT, 100, true)`, `(2, IT, 200, true)`, `(3, IT, 50, false)`, `(4, HR, 90, true)` with `HAVING COUNT(*) >= 2`):

| Step | Clause | State After Step |
|------|--------|-----------------|
| **1** | `FROM employees` | 4 rows loaded |
| **2** | `WHERE is_active = TRUE` | 3 rows remain (row `3` dropped **before** averaging!) |
| **3** | `GROUP BY department_id` | Bucket `IT`: `[100, 200]`; Bucket `HR`: `[90]` |
| **4** | `HAVING COUNT(*) >= 2` | Bucket `HR` dropped (`count = 1`); Bucket `IT` survives |
| **5** | `SELECT department_id, AVG(salary) AS avg_sal` | `(IT, 150)` |
| **7–8** | `ORDER BY avg_sal DESC LIMIT 3` | Returns `(IT, 150)` |

---

## 💡 Conceptual Depth Progression

```text
SELECT vs Execution Order Gap
        ↓
Where Aliases Are Visible (ORDER BY yes, WHERE/HAVING no)
        ↓
WHERE (Row Filter) vs HAVING (Group Filter)
        ↓
Why Window Functions Can't Go in WHERE
        ↓
DISTINCT vs ORDER BY Interaction
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Common Error / Question | Why It Happens | Fix |
|-------------------------|----------------|-----|
| **`WHERE AVG(salary) > 5000` fails** | Aggregates aren't computed until after `GROUP BY` (Step 3/4). | Move aggregate condition to `HAVING`. |
| **`WHERE ROW_NUMBER() OVER(...) = 1` fails** | Window functions run in Step 5 (`SELECT`), *after* `WHERE` and `HAVING`. | Wrap in a CTE, then filter `WHERE rn = 1` outside. |
| **`SELECT DISTINCT a ORDER BY b` fails** | `DISTINCT` (Step 6) collapses rows before `ORDER BY` (Step 7); `b` isn't in output! | Include `b` in `SELECT` or aggregate `b`. |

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
| 1 | Recyclable and Low Fat Products | <a href="https://leetcode.com/problems/recyclable-and-low-fat-products/" target="_blank">LeetCode 1757</a> | Basic `WHERE` row filtering. |
| 2 | Big Countries | <a href="https://leetcode.com/problems/big-countries/" target="_blank">LeetCode 595</a> | Multi-condition `WHERE` filtering + projection. |
| 3 | Article Views I | <a href="https://leetcode.com/problems/article-views-i/" target="_blank">LeetCode 1148</a> | `WHERE` + `DISTINCT` + `ORDER BY` execution order. |

### 2. Core (3 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 4 | Not Boring Movies | <a href="https://leetcode.com/problems/not-boring-movies/" target="_blank">LeetCode 620</a> | `WHERE` filtering + modulo + `ORDER BY`. |
| 5 | Classes More Than 5 Students | <a href="https://leetcode.com/problems/classes-more-than-5-students/" target="_blank">LeetCode 596</a> | `GROUP BY` + `HAVING` vs `WHERE`. |
| 6 | Customer Placing the Largest Number of Orders | <a href="https://leetcode.com/problems/customer-placing-the-largest-number-of-orders/" target="_blank">LeetCode 586</a> | `GROUP BY` + `ORDER BY COUNT(*) DESC` + `LIMIT 1`. |

### 3. Advanced (2 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 7 | Explain why `SELECT` aliases work in `ORDER BY` in PostgreSQL/MySQL, yet fail in `WHERE`. | Engine Internals | Step 2 (`WHERE`) vs Step 5 (`SELECT`) vs Step 7 (`ORDER BY`). |
| 8 | Why does `OFFSET 1000000 LIMIT 10` get slower as page numbers grow? | Pagination Internals | DB must scan & discard 1,000,000 rows before slicing 10 (Keyset pagination fix). |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | A teammate wrote `SELECT dept, AVG(sal) FROM emp GROUP BY dept HAVING dept = 'Sales'`. It works, so why is it bad? | Easy-Medium | Explain wasted full-table grouping vs filtering early in `WHERE`. |
| 10 | You write `SELECT id, ROW_NUMBER() OVER (ORDER BY score DESC) AS r FROM players WHERE r <= 3` and SQL throws an error. Why? | Medium | Window functions execute in `SELECT` (Step 5), after `WHERE` (Step 2). |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** Moving `dept = 'Sales'` to `WHERE` drops all other departments *before* `GROUP BY` hashes/sorts them, and lets an index on `dept` be used.
- **Scenario 10:** Wrap the window function inside a CTE (`WITH ranked AS (...)`) and apply `WHERE r <= 3` in the outer query.
</details>

---

## 🏆 Mastery Criteria

- [ ] Recite all 8 SQL logical execution steps in exact order.
- [ ] Explain why aliases work in `ORDER BY` but fail in `WHERE` and `HAVING`.
- [ ] Know immediately when a filter belongs in `WHERE` vs `HAVING` vs an outer CTE.

---

## ➡️ Next Step

Move to **[Pattern 02: Filtering, NULLs & Conditional Logic](./Pattern-02-Filtering-Nulls-and-Conditional-Logic.md)** to stop `NULL` from silently destroying your `!=` and `NOT IN` queries!

