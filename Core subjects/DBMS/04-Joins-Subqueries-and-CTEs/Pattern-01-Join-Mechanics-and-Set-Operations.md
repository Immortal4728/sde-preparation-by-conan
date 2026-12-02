# Pattern 1: Join Mechanics & Set Operations

> Combine data across tables accurately—avoiding the silent `LEFT JOIN` $\rightarrow$ `INNER JOIN` conversion bug and accidental Cartesian explosions.

---

## 🔍 Beginner Audit: The Silent `LEFT JOIN` Killer

Suppose you want **all customers**, plus their orders from **2026** (customers with no 2026 orders should still show up with `NULL`):

- ❌ **Wrong (Filter in `WHERE`):**
  ```sql
  SELECT c.name, o.id
  FROM customers c
  LEFT JOIN orders o ON c.id = o.customer_id
  WHERE o.order_year = 2026; -- ❌ SILENTLY TURNS LEFT JOIN INTO INNER JOIN!
  ```
  *Why?* For a customer with no orders, `o.order_year` is `NULL`. `WHERE NULL = 2026` is `UNKNOWN`, so `WHERE` **deletes that customer**!
- ✅ **Correct (Filter Right Table in `ON`):**
  ```sql
  SELECT c.name, o.id
  FROM customers c
  LEFT JOIN orders o
    ON c.id = o.customer_id AND o.order_year = 2026; -- ✅ Preserves all customers!
  ```

---

## Core Technical Intuition — Join Matching & `UNION` vs `UNION ALL`

Core mental model:

> **"Does my condition decide WHICH rows match (`ON`), or WHICH final rows survive (`WHERE`)?"**

```text
Table A: [1, 2, 3]    Table B: [2, 3, 4]

INNER JOIN:      [2, 3]
LEFT JOIN:       [1(NULL), 2, 3]
LEFT Anti-Join:  [1]               <-- LEFT JOIN ... WHERE B.id IS NULL
FULL OUTER JOIN: [1(NULL), 2, 3, (NULL)4]
```

### Set Operations: `UNION` vs `UNION ALL` vs `INTERSECT` vs `EXCEPT`
- **`UNION`:** Stacks two result sets vertically AND **sorts/hashes to remove duplicates** (slower!).
- **`UNION ALL`:** Stacks two result sets vertically **without deduplicating** ($O(N)$ streaming—much faster! Always default to `UNION ALL` unless duplicates must be removed).
- **`INTERSECT`:** Returns only rows present in **both** queries (deduplicated).
- **`EXCEPT` (`MINUS` in Oracle):** Returns rows in Query A that are **NOT** in Query B. *(Note: MySQL added `INTERSECT`/`EXCEPT` in 8.0.31; earlier MySQL versions emulate them using `INNER JOIN` / `LEFT JOIN ... IS NULL`.)*

---

## 🛠️ Standard SQL Templates

### 1. Anti-Join Pattern (Find rows in A with NO match in B)
```sql
SELECT u.id, u.name
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE o.id IS NULL; -- Only unmatched users survive!
```

### 2. `CROSS JOIN` + `LEFT JOIN` (All Combinations Grid — e.g. Student × Subject)
```sql
SELECT s.student_id, sub.subject_name, COUNT(e.subject_name) AS attended_exams
FROM students s
CROSS JOIN subjects sub
LEFT JOIN examinations e
    ON s.student_id = e.student_id AND sub.subject_name = e.subject_name
GROUP BY s.student_id, sub.subject_name;
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Tracing `A = [1, 1, 2]` joined with `B = [1, 1, 3]` (Notice duplicates!):

| Join Type | Resulting Row Count | Matched Pairs |
|-----------|---------------------|---------------|
| `INNER JOIN ON A.x = B.x` | **4 rows!** ($2 \times 2$ for value `1`) | `(1,1), (1,1), (1,1), (1,1)` |
| `LEFT JOIN ON A.x = B.x` | **5 rows!** (4 for `1` + `(2, NULL)`) | Same 4 + `(2, NULL)` |
| `CROSS JOIN` | **9 rows!** ($3 \times 3$) | Every A paired with every B |

---

## 💡 Conceptual Depth Progression

```text
INNER vs LEFT vs RIGHT vs FULL
        ↓
ON vs WHERE Filter Placement
        ↓
Anti-Join (LEFT JOIN + IS NULL)
        ↓
Many-to-Many Join Multiplication Trap
        ↓
CROSS JOIN for Complete Grids
        ↓
UNION vs UNION ALL
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Scenario | Correct Choice | Why? |
|----------|----------------|------|
| **Combine two disjoint queries (no overlap possible)** | **`UNION ALL`** | Avoids expensive sort/dedup pass of `UNION`. |
| **Joining two 1:N child tables (`users` $\rightarrow$ `orders` AND `users` $\rightarrow$ `payments`)** | **Aggregate BEFORE joining (CTE)** | Joining two independent 1:N tables directly causes a **Cartesian multiplication** ($N \times M$ rows), inflating `SUM()`! |
| **Missing `ON` clause or wrong non-unique join key** | **Check cardinality** | Joining on a non-unique column silently multiplies rows. |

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
| 1 | Combine Two Tables | <a href="https://leetcode.com/problems/combine-two-tables/" target="_blank">LeetCode 175</a> | Basic `LEFT JOIN` preserving unmatched rows. |
| 2 | Replace Employee ID With The Unique Identifier | <a href="https://leetcode.com/problems/replace-employee-id-with-the-unique-identifier/" target="_blank">LeetCode 1378</a> | `LEFT JOIN` lookup. |
| 3 | Customer Who Visited but Did Not Make Any Transactions | <a href="https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/" target="_blank">LeetCode 1581</a> | Anti-Join (`LEFT JOIN ... WHERE t.id IS NULL`) + `GROUP BY`. |

### 2. Core (4 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 4 | Students and Examinations | <a href="https://leetcode.com/problems/students-and-examinations/" target="_blank">LeetCode 1280</a> | `CROSS JOIN` + `LEFT JOIN` + `COUNT(e.col)`. |
| 5 | Confirmation Rate | <a href="https://leetcode.com/problems/confirmation-rate/" target="_blank">LeetCode 1934</a> | `LEFT JOIN` + conditional average handling 0 actions. |
| 6 | Average Selling Price | <a href="https://leetcode.com/problems/average-selling-price/" target="_blank">LeetCode 1251</a> | Range-based `LEFT JOIN` (`BETWEEN start_date AND end_date`) + `COALESCE`. |
| 7 | Movie Rating | <a href="https://leetcode.com/problems/movie-rating/" target="_blank">LeetCode 1341</a> | `UNION ALL` combining two independent top-1 queries. |

### 3. Advanced (2 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 8 | Primary Department for Each Employee | <a href="https://leetcode.com/problems/primary-department-for-each-employee/" target="_blank">LeetCode 1789</a> | `UNION` vs Window Function count. |
| 9 | Trips and Users | <a href="https://leetcode.com/problems/trips-and-users/" target="_blank">LeetCode 262</a> | Multi-join to the same lookup table (`users` joined twice: client & driver). |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 10 | You join `users` to both `orders` and `support_tickets` in one query to compute `SUM(order_amount)` and `COUNT(ticket_id)`. Suddenly every user's `SUM(order_amount)` is 3× too high! Why? | Medium | Spot **Fan-Out / Cartesian Multiplication** when joining two 1:N child tables directly. |
| 11 | Why do Senior Engineers tell you to prefer `UNION ALL` over `UNION`? | Easy | `UNION` forces an extra sort/hash deduplication step across all columns. |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 10:** If a user has 2 orders and 3 tickets, joining both produces $2 \times 3 = 6$ rows, tripling each order! Fix by aggregating `orders` and `tickets` in separate CTEs *before* joining to `users`.
- **Scenario 11:** Only use `UNION` when overlapping duplicates actually exist and must be removed.
</details>

---

## 🏆 Mastery Criteria

- [ ] Predict exact row counts when joining tables with duplicate keys.
- [ ] Never accidentally turn a `LEFT JOIN` into an `INNER JOIN` via `WHERE`.
- [ ] Spot and fix Fan-Out multiplication when joining multiple 1:N child tables.

---

## ➡️ Next Step

Move to **[Pattern 02: Self-Joins & Hierarchical Data](./Pattern-02-Self-Joins-and-Hierarchical-Data.md)** to compare rows within the same table!

