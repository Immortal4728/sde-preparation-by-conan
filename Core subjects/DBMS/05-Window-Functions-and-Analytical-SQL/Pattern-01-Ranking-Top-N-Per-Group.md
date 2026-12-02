# Pattern 1: Ranking & Top-N Per Group

> Solve "Top 3 salaries per department" or "Latest order per customer" cleanly in one scan using `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()` inside a CTE.

---

## 🔍 Beginner Audit: Why `GROUP BY` + `LIMIT` Fails "Top N Per Group"

Suppose you need the **top 3 highest-paid employees in EACH department**:

- ❌ **`ORDER BY salary DESC LIMIT 3`:** Gives top 3 across the **whole company**, not per department!
- ❌ **`GROUP BY department_id` + `MAX(salary)`:** Only gives the #1 salary number—cannot give you the employee's name, and cannot give #2 or #3!
- ✅ **Window Function + CTE (`DENSE_RANK()` / `ROW_NUMBER()`):** Assigns a rank inside each department partition, then filters `WHERE rnk <= 3` in the outer query!

---

## Core Technical Intuition — `ROW_NUMBER` vs `RANK` vs `DENSE_RANK`

Core mental model:

> **"Partition the table by group, sort each group, stamp a rank on every row, then filter by rank outside the CTE."**

```text
Scores in Partition: [100, 100, 90, 80]

ROW_NUMBER() :  1,   2,   3,   4   <-- Always unique! Great for deduplicating / strict N rows.
RANK()       :  1,   1,   3,   4   <-- Olympic style: ties share rank, skips next number(s).
DENSE_RANK() :  1,   1,   2,   3   <-- Top-N distinct values! (e.g. "Top 3 unique salaries").
NTILE(2)     :  1,   1,   2,   2   <-- Splits sorted rows into N equal buckets (quartiles, percentiles).
```

---

## 🛠️ Standard SQL Templates

### 0. Nth Highest Salary — 3 Interview Approaches
```sql
-- Approach 1 (Best & Portable): DENSE_RANK()
WITH ranked AS (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk FROM employees
)
SELECT MAX(salary) AS nth_salary FROM ranked WHERE rnk = 2; -- MAX() returns NULL if missing!

-- Approach 2: DISTINCT + LIMIT / OFFSET
SELECT (SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1) AS nth_salary;

-- Approach 3 (Classic Correlated Subquery — works without Window Functions):
SELECT DISTINCT e1.salary
FROM employees e1
WHERE 2 - 1 = (SELECT COUNT(DISTINCT e2.salary) FROM employees e2 WHERE e2.salary > e1.salary);
```

### 1. Top-K Per Group (The Universal Pattern)
```sql
WITH ranked AS (
    SELECT
        d.name AS department,
        e.name AS employee,
        e.salary,
        DENSE_RANK() OVER (
            PARTITION BY e.department_id
            ORDER BY e.salary DESC
        ) AS rnk
    FROM employee e
    JOIN department d ON e.department_id = d.id
)
SELECT department, employee, salary
FROM ranked
WHERE rnk <= 3;
```

### 2. Deduplicating / Latest Record Per User (`ROW_NUMBER() = 1`)
```sql
WITH latest_orders AS (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY user_id
               ORDER BY created_at DESC, id DESC -- Tie-breaker guarantees determinism!
           ) AS rn
    FROM orders
)
SELECT * FROM latest_orders WHERE rn = 1;
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Tracing **Department Top Three Salaries (`LeetCode 185`)** for `IT = [90k, 85k, 85k, 70k, 60k]`:

| Employee | Salary | `ROW_NUMBER()` | `RANK()` | `DENSE_RANK()` | Kept by `DENSE_RANK <= 3`? |
|----------|--------|----------------|----------|----------------|----------------------------|
| Max | `90k` | `1` | `1` | `1` | ✅ Yes |
| Joe | `85k` | `2` | `2` | `2` | ✅ Yes |
| Randy | `85k` | `3` | `2` | `2` | ✅ Yes |
| Will | `70k` | `4` | `4` | `3` | ✅ Yes *(Notice `RANK()` would drop Will!)* |
| Janet | `60k` | `5` | `5` | `4` | ❌ No |

---

## 💡 Conceptual Depth Progression

```text
OVER () Across Whole Table
        ↓
PARTITION BY + ORDER BY
        ↓
ROW_NUMBER vs RANK vs DENSE_RANK (Tie Semantics)
        ↓
CTE + Filter (WHERE rn <= K)
        ↓
Deterministic Tie-Breaking (ORDER BY ts DESC, id DESC)
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Problem Wording | Which Function? | Why? |
|-----------------|-----------------|------|
| **"Top 3 highest distinct salaries per dept"** | **`DENSE_RANK()`** | Ties share a rank and no rank numbers are skipped. |
| **"Keep only the single latest event per user"** | **`ROW_NUMBER()`** | Must pick strictly 1 row even if two timestamps tie (add `id DESC` tie-breaker). |
| **"Nth highest salary across whole table (return NULL if missing)"** | **`DENSE_RANK()`** + `MAX(...)` / `LIMIT 1 OFFSET N-1` | `MAX()` safely returns `NULL` when no row matches `rnk = N`. |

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
| 1 | Rank Scores | <a href="https://leetcode.com/problems/rank-scores/" target="_blank">LeetCode 178</a> | Direct `DENSE_RANK()` ordering. |
| 2 | Second Highest Salary | <a href="https://leetcode.com/problems/second-highest-salary/" target="_blank">LeetCode 176</a> | `DENSE_RANK()` + handling missing 2nd rank (`NULL`). |
| 3 | Nth Highest Salary | <a href="https://leetcode.com/problems/nth-highest-salary/" target="_blank">LeetCode 177</a> | Parameterized `DENSE_RANK() = N`. |

### 2. Core (3 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 4 | Department Highest Salary | <a href="https://leetcode.com/problems/department-highest-salary/" target="_blank">LeetCode 184</a> | Top-1 per group with ties (`RANK()` / `DENSE_RANK()`). |
| 5 | Product Sales Analysis III | <a href="https://leetcode.com/problems/product-sales-analysis-iii/" target="_blank">LeetCode 1070</a> | `RANK() OVER (PARTITION BY product_id ORDER BY year ASC) = 1`. |
| 6 | Product Price at a Given Date | <a href="https://leetcode.com/problems/product-price-at-a-given-date/" target="_blank">LeetCode 1164</a> | Latest record before cutoff using `ROW_NUMBER()`. |

### 3. Advanced (2 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 7 | Department Top Three Salaries | <a href="https://leetcode.com/problems/department-top-three-salaries/" target="_blank">LeetCode 185</a> | Canonical Top-3 per group with `DENSE_RANK() <= 3`. |
| 8 | Write a query to fetch the **median** salary of each department without a built-in `MEDIAN()` function. | Analytical SQL | `ROW_NUMBER()` + `COUNT(*) OVER (PARTITION BY dept)` midpoint trick. |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | A `user_sessions` table has millions of rows. You need each user's **most recent login IP**. A teammate wrote a correlated subquery `WHERE login_time = (SELECT MAX(login_time) ...)`. Why might this return duplicate rows per user AND run slowly? | Medium | Ties in `MAX(login_time)` return 2 rows + correlated scan; fix with `ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_time DESC, id DESC) = 1`. |
| 10 | You tried `SELECT * FROM emp WHERE ROW_NUMBER() OVER (ORDER BY sal DESC) = 1` and got a syntax error. Why? | Easy | Window functions evaluate in `SELECT` (Step 5), after `WHERE` (Step 2). |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** If a user logged in twice in the same millisecond, `MAX(login_time)` matches both rows! `ROW_NUMBER()` with a secondary `id DESC` tie-breaker guarantees strictly 1 row in a single pass.
- **Scenario 10:** Wrap the window function in a CTE, then filter in the outer `WHERE`.
</details>

---

## 🏆 Mastery Criteria

- [ ] Contrast `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()` instantly on tied data.
- [ ] Write Top-K per group using a CTE without syntax or tie bugs.
- [ ] Explain why `ORDER BY` inside `OVER()` needs a deterministic tie-breaker (`id`) when using `ROW_NUMBER()`.

---

## ➡️ Next Step

Move to **[Pattern 02: Running Totals, Moving Windows & `LAG`/`LEAD`](./Pattern-02-Running-Totals-Moving-Windows-and-Lead-Lag.md)** to master cumulative sums, 7-day moving averages, and consecutive streaks!

