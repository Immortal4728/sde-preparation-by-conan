# Pattern 3: Grouping, `HAVING` & Aggregates

> Collapse millions of rows into meaningful summaries—while avoiding `COUNT` + `NULL` bugs and `GROUP BY` projection errors.

---

## 🔍 Beginner Audit: `COUNT(*)` vs `COUNT(col)` vs `COUNT(DISTINCT col)`

Suppose `orders` has 4 rows with `discount = [10, 20, 10, NULL]`:
- `COUNT(*)` $\rightarrow$ **`4`** (Counts total rows, **including `NULL`s**).
- `COUNT(discount)` $\rightarrow$ **`3`** (**Ignores `NULL`s!**).
- `COUNT(DISTINCT discount)` $\rightarrow$ **`2`** (Counts unique non-NULL values: `10`, `20`).
- `AVG(discount)` $\rightarrow$ **`(10 + 20 + 10) / 3 = 13.33`**, NOT divided by `4`! (`SUM`, `AVG`, `MIN`, `MAX` all ignore `NULL`s).

---

## Core Technical Intuition — Bucketing & Conditional Aggregation

Core mental model:

> **"GROUP BY puts rows into separate buckets. Every column in SELECT must either be a bucket label OR be squashed into 1 value by an aggregate."**

```text
Input Rows (department, salary)         GROUP BY department        Aggregate (SUM / COUNT)
┌──────┬────────┐                      Bucket 'IT':               ('IT',  250)
│ IT   │ 100    │ ───────────────┐     [100, 150]  ─────────────►
│ HR   │ 80     │ ─────────┐     │
│ IT   │ 150    │ ─────────┼─────┘     Bucket 'HR':               ('HR',   80)
└──────┴────────┘          └─────────► [80]        ─────────────►
```

### The Power Pattern: Conditional Aggregation (`SUM(CASE WHEN ...)`)
Instead of running 2 separate queries or self-joins to count approved vs. total transactions in one pass:
```sql
SELECT
    country,
    COUNT(*) AS total_txns,
    SUM(CASE WHEN state = 'approved' THEN 1 ELSE 0 END) AS approved_txns,
    SUM(CASE WHEN state = 'approved' THEN amount ELSE 0 END) AS approved_amount
FROM transactions
GROUP BY country;
```

---

## 🛠️ Standard SQL Templates

### 1. Empty Table Edge Case with Aggregates
```sql
-- If 'orders' is completely empty:
SELECT COUNT(*) FROM orders;  -- Returns 0 (1 row!)
SELECT SUM(amount) FROM orders; -- Returns NULL (1 row!)
-- If you add GROUP BY user_id on an empty table -> Returns 0 ROWS!
```

### 2. All-Items Matching ("Customers Who Bought All Products")
```sql
SELECT customer_id
FROM customer
GROUP BY customer_id
HAVING COUNT(DISTINCT product_key) = (SELECT COUNT(*) FROM product);
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Tracing `COUNT(x)` vs `AVG(x)` vs `COUNT(*)` on `scores = [10, NULL, 20, NULL]`:

| Aggregate | What Values Are Included? | Result |
|-----------|---------------------------|--------|
| `COUNT(*)` | All 4 rows | `4` |
| `COUNT(score)` | `10, 20` (skips `NULL`) | `2` |
| `SUM(score)` | `10 + 20` (if all are `NULL`, returns `NULL`!) | `30` |
| `AVG(score)` | `(10 + 20) / 2` (divides by non-NULL count!) | `15` |
| `AVG(COALESCE(score, 0))` | `(10 + 0 + 20 + 0) / 4` (treats `NULL` as `0`) | `7.5` |

---

## 💡 Conceptual Depth Progression

```text
Basic Aggregates (COUNT, SUM, AVG, MIN, MAX)
        ↓
NULL Behavior in Aggregates (COUNT(*) vs COUNT(col))
        ↓
GROUP BY Projection Rule
        ↓
HAVING (Filtering Groups)
        ↓
Conditional Aggregation (SUM(CASE WHEN ...))
        ↓
Relational Division (COUNT(DISTINCT) = Total)
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Problem Requirement | Correct Pattern | Why? |
|---------------------|-----------------|------|
| **Keep original individual rows AND show group average** | **Window Function (`AVG(sal) OVER (PARTITION BY dept)`)** | `GROUP BY` collapses rows into 1 row per group! |
| **Count two conditions side-by-side in 1 scan** | **Conditional Aggregation (`SUM(CASE WHEN ...)`)** | Avoids scanning the table twice or doing messy subqueries. |
| **Ensure groups with 0 matches still appear** | **`LEFT JOIN` + `COUNT(child.id)`** | `COUNT(*)` would return `1` for an unmatched `LEFT JOIN` row because the left row exists! |

---

## 📊 Difficulty Distribution

| Depth Tier | Count |
|------------|-------|
| **Foundation** | 3 |
| **Core** | 4 |
| **Advanced** | 2 |
| **Interview Recognition (Pattern Hidden)** | 2 |
| **Total** | **11** |

---

## 🎯 Question Progression (Curated 11-Question Set)

### 1. Foundation (3 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 1 | Game Play Analysis I | <a href="https://leetcode.com/problems/game-play-analysis-i/" target="_blank">LeetCode 511</a> | `GROUP BY` + `MIN(event_date)`. |
| 2 | Number of Unique Subjects Taught by Each Teacher | <a href="https://leetcode.com/problems/number-of-unique-subjects-taught-by-each-teacher/" target="_blank">LeetCode 2356</a> | `COUNT(DISTINCT subject_id)` per group. |
| 3 | Find Followers Count | <a href="https://leetcode.com/problems/find-followers-count/" target="_blank">LeetCode 1729</a> | `GROUP BY` + `COUNT` + `ORDER BY`. |

### 2. Core (4 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 4 | Project Employees I | <a href="https://leetcode.com/problems/project-employees-i/" target="_blank">LeetCode 1075</a> | `JOIN` + `GROUP BY` + `ROUND(AVG(...), 2)`. |
| 5 | Monthly Transactions I | <a href="https://leetcode.com/problems/monthly-transactions-i/" target="_blank">LeetCode 1193</a> | Conditional Aggregation (`SUM(CASE WHEN ...)`). |
| 6 | Queries Quality and Percentage | <a href="https://leetcode.com/problems/queries-quality-and-percentage/" target="_blank">LeetCode 1211</a> | `AVG(CASE WHEN ... THEN 1.0 ELSE 0 END) * 100`. |
| 7 | User Activity for the Past 30 Days I | <a href="https://leetcode.com/problems/user-activity-for-the-past-30-days-i/" target="_blank">LeetCode 1141</a> | Date range `WHERE` + `COUNT(DISTINCT user_id)`. |

### 3. Advanced (2 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 8 | Customers Who Bought All Products | <a href="https://leetcode.com/problems/customers-who-bought-all-products/" target="_blank">LeetCode 1045</a> | Relational division via `HAVING COUNT(DISTINCT ...) = (SELECT COUNT(*))`. |
| 9 | Percentage of Users Attended a Contest | <a href="https://leetcode.com/problems/percentage-of-users-attended-a-contest/" target="_blank">LeetCode 1633</a> | Combining group counts with total table count subquery. |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 10 | You do `SELECT u.id, COUNT(*) FROM users u LEFT JOIN orders o ON u.id = o.user_id GROUP BY u.id`. A user with ZERO orders shows `1` instead of `0`! Why? | Medium | `COUNT(*)` counts the unmatched `LEFT JOIN` row; must use `COUNT(o.id)`! |
| 11 | In MySQL/Postgres, why does `SELECT dept, emp_name, MAX(salary) FROM employees GROUP BY dept` throw an error (or return a random `emp_name`)? | Easy-Medium | `emp_name` is neither in `GROUP BY` nor aggregated—which employee's name in the bucket should SQL pick? |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 10:** `LEFT JOIN` preserves the `users` row with `o.id = NULL`. `COUNT(*)` counts the row (`1`), whereas `COUNT(o.id)` ignores `NULL` and returns `0`.
- **Scenario 11:** To get the name of the employee who *has* the `MAX(salary)`, use a Window Function (`ROW_NUMBER()` / `RANK()`) or `WHERE (dept, salary) IN (...)`.
</details>

---

## 🏆 Mastery Criteria

- [ ] Differentiate `COUNT(*)`, `COUNT(col)`, and `COUNT(DISTINCT col)` instantly.
- [ ] Explain why `LEFT JOIN` + `COUNT(*)` gives `1` instead of `0` for unmatched rows.
- [ ] Write Conditional Aggregation (`SUM(CASE WHEN ...)` / `AVG(CASE WHEN ...)`) cleanly in 1 pass.

---

## ➡️ Next Step

Move to **[Section 04: Joins, Subqueries & CTEs](../04-Joins-Subqueries-and-CTEs/README.md)** to master multi-table combinations and hierarchical queries!

