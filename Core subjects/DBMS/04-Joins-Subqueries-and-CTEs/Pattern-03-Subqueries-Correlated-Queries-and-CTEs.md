# Pattern 3: Subqueries, Correlated Queries & CTEs

> Break complex multi-step SQL into clean modular blocks (`WITH` CTEs), and recognize when a correlated subquery silently executes in $O(N^2)$ time.

---

## 🔍 Beginner Audit: Non-Correlated vs. Correlated Subquery

- **Non-Correlated Subquery:** Runs **once**, independent of the outer query.
  ```sql
  -- Runs inner query ONCE, returns e.g. 75000, then scans employees
  SELECT name FROM employees WHERE salary > (SELECT AVG(salary) FROM employees);
  ```
- **Correlated Subquery:** References a column from the outer query (`e.dept_id`), so conceptually it runs **once PER outer row** ($O(N \times M)$ if unoptimized)!
  ```sql
  -- Conceptually runs inner AVG() for EVERY employee row!
  SELECT e.name
  FROM employees e
  WHERE e.salary > (
      SELECT AVG(e2.salary) FROM employees e2 WHERE e2.dept_id = e.dept_id
  );
  ```
- ✅ **Cleaner & Faster Fix:** Use a **CTE (`WITH`)** or a **Window Function** (`AVG(salary) OVER (PARTITION BY dept_id)`).

---

## Core Technical Intuition — Modularizing with CTEs (`WITH`)

Core mental model:

> **"Can I compute an intermediate virtual table (`WITH step1 AS (...)`) so the final `SELECT` reads like plain English?"**

```text
Messy Nested Subqueries:           Clean CTE Pipeline:
SELECT ... FROM (                  WITH step1 AS ( ... ),
  SELECT ... FROM (                     step2 AS ( ... FROM step1 ... )
    SELECT ...                     SELECT ... FROM step2;
  ) t1
) t2;
```

### `EXISTS` vs `IN` (Know the Engine Difference!)
- **`IN (subquery)`:** Materializes the subquery list and checks membership. Dangerous with `NOT IN` + `NULL`s!
- **`EXISTS (subquery)`:** Short-circuits! Stops scanning the inner query **the instant it finds the first matching row** (`TRUE`), and **never breaks on `NULL`s** (`NOT EXISTS`).

---

## 🛠️ Standard SQL Templates

### 1. Multi-Step CTE Pipeline
```sql
WITH dept_avg AS (
    SELECT dept_id, AVG(salary) AS avg_sal
    FROM employees
    GROUP BY dept_id
)
SELECT e.name, e.salary, d.avg_sal
FROM employees e
JOIN dept_avg d ON e.dept_id = d.dept_id
WHERE e.salary > d.avg_sal;
```

### 2. Safe Existence Check (`EXISTS` / `NOT EXISTS`)
```sql
-- Find customers who have placed at least one order > $500
SELECT c.id, c.name
FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o
    WHERE o.customer_id = c.id AND o.amount > 500
);
```

### 3. Recursive CTE (Org Chart / Tree Traversal)
```sql
WITH RECURSIVE org_tree AS (
    -- Base case: CEO (no manager)
    SELECT id, name, manager_id, 1 AS level
    FROM employees WHERE manager_id IS NULL
    UNION ALL
    -- Recursive step: Direct reports
    SELECT e.id, e.name, e.manager_id, t.level + 1
    FROM employees e
    JOIN org_tree t ON e.manager_id = t.id
)
SELECT * FROM org_tree;
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Tracing `EXISTS` short-circuiting on `Customer 1` (who has 10,000 orders, and order #2 is `> 500`):

| Step | Action | Result |
|------|--------|--------|
| 1 | Outer query reads `Customer 1` | Enters `EXISTS` |
| 2 | Inner query checks Order #1 (`$20`) | No match |
| 3 | Inner query checks Order #2 (`$800`) | **Match found! Immediately returns `TRUE`!** |
| 4 | Remaining 9,998 orders | **Skipped!** Outer query keeps `Customer 1`. |

---

## 💡 Conceptual Depth Progression

```text
Scalar & List Subqueries
        ↓
Correlated Subqueries (Outer Reference)
        ↓
EXISTS / NOT EXISTS (Short-circuit & NULL-safe)
        ↓
CTEs (WITH ... AS) for Readability
        ↓
Derived Tables vs Window Functions
        ↓
Recursive CTEs (Trees / Graphs / Series Generation)
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Construct | When to Use | When to Avoid |
|-----------|-------------|---------------|
| **CTE (`WITH`)** | Multi-step logic, reused sub-results, recursive trees. | Over-nesting trivial 1-table filters. |
| **`NOT EXISTS`** | Finding missing rows when subquery could contain `NULL`s. | Never swap for `NOT IN` unless `NOT NULL` is guaranteed. |
| **Recursive CTE** | Unknown hierarchy depth (org charts, category trees, number series). | Fixed 1-level lookup (a simple Self-Join is faster). |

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
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 1 | Biggest Single Number | <a href="https://leetcode.com/problems/biggest-single-number/" target="_blank">LeetCode 619</a> | Subquery in `FROM` / scalar `MAX()` returning `NULL` when empty. |
| 2 | Second Highest Salary | <a href="https://leetcode.com/problems/second-highest-salary/" target="_blank">LeetCode 176</a> | Subquery + `NULL` edge case when only 1 distinct salary exists. |

### 2. Core (4 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 3 | Immediate Food Delivery II | <a href="https://leetcode.com/problems/immediate-food-delivery-ii/" target="_blank">LeetCode 1174</a> | Finding first order per customer via CTE/subquery `(customer_id, MIN(order_date))`. |
| 4 | Product Sales Analysis III | <a href="https://leetcode.com/problems/product-sales-analysis-iii/" target="_blank">LeetCode 1070</a> | Filtering rows matching `(product_id, first_year)` via CTE/subquery. |
| 5 | Game Play Analysis IV | <a href="https://leetcode.com/problems/game-play-analysis-iv/" target="_blank">LeetCode 550</a> | CTE for first login date + `LEFT JOIN` next day. |
| 6 | Product Price at a Given Date | <a href="https://leetcode.com/problems/product-price-at-a-given-date/" target="_blank">LeetCode 1164</a> | Latest price before cutoff date + `UNION ALL` / `LEFT JOIN` default `10`. |

### 3. Advanced (2 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 7 | Investments in 2016 | <a href="https://leetcode.com/problems/investments-in-2016/" target="_blank">LeetCode 585</a> | Combining two grouping conditions via CTEs or Window Functions. |
| 8 | Write a Recursive CTE to generate numbers `1` through `100` or find all subordinates under a VP. | Recursion | Base case + `UNION ALL` recursive term. |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | Why does `SELECT name FROM emp e WHERE salary > (SELECT AVG(salary) FROM emp WHERE dept = e.dept)` time out on 1M rows, and how do you rewrite it? | Medium | Replace correlated per-row subquery with a single CTE (`GROUP BY dept`) or Window Function. |
| 10 | Compare **CTE** vs **Temp Table** vs **Subquery** in an interview. | Medium | Readability/optimizer-inlining (CTE) vs materialized indexed scratchpad (Temp Table). |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** Compute `dept_avg` once in a CTE (or `AVG(salary) OVER (PARTITION BY dept)`) instead of re-aggregating per employee.
- **Scenario 10:** CTEs live only for the duration of 1 query and are great for readability; Temp Tables persist across statements in a session and can have their own indexes when intermediate results are huge.
</details>

---

## 🏆 Mastery Criteria

- [ ] Distinguish correlated vs. non-correlated subqueries instantly.
- [ ] Explain why `EXISTS` beats `IN` for large/nullable subqueries.
- [ ] Write clean multi-step CTEs and basic `WITH RECURSIVE` trees.

---

## ➡️ Next Step

Move to **[Section 05: Window Functions & Analytical SQL](../05-Window-Functions-and-Analytical-SQL/README.md)** — the single highest-ROI SQL topic in modern Tier-1 interviews!

