# Pattern 2: Self-Joins & Hierarchical Data

> Join a table to **itself** using two distinct aliases whenever you need to compare a row against its parent, previous day, consecutive neighbor, or paired event.

---

## 🔍 Beginner Audit: Why Would a Table Join Itself?

SQL operations normally compare columns **within a single row**. If you need to compare **two different rows in the same table** (e.g., Employee vs Manager, Today vs Yesterday, Start Event vs End Event), you can't do `WHERE salary > manager_salary` directly because they live in different rows!

- ❌ **Impossible in 1 scan without correlation:** Comparing `row[i]` with `row[j]` in the same table alias.
- ✅ **Self-Join (`FROM tbl a JOIN tbl b ON ...`):** Pretend two identical copies of the table exist (`a` and `b`), then link them on the relationship!

---

## Core Technical Intuition — Two Copies of One Table

Core mental model:

> **"If I give this table two aliases (`curr` and `prev`, or `emp` and `mgr`), what condition links one row to its partner row?"**

```text
employees AS emp                   employees AS mgr
┌────┬───────┬────────┐            ┌────┬───────┬────────┐
│ id │ name  │ mgr_id │            │ id │ name  │ mgr_id │
├────┼───────┼────────┤            ├────┼───────┼────────┤
│ 1  │ Alice │ 3      │ ──matches─►│ 3  │ Bob   │ NULL   │
│ 2  │ Sam   │ 3      │ ──matches─►│ 3  │ Bob   │ NULL   │
└────┴───────┴────────┘            └────┴───────┴────────┘
```

---

## 🛠️ Standard SQL Templates

### 1. Parent-Child Hierarchy (Employee > Manager)
```sql
SELECT e.name AS employee
FROM employee e
JOIN employee m ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

### 2. Consecutive Date Comparison (Today vs Yesterday)
```sql
SELECT w1.id
FROM weather w1
JOIN weather w2
  ON w1.record_date = w2.record_date + INTERVAL '1 day' -- (MySQL: DATE_ADD / DATEDIFF = 1)
WHERE w1.temperature > w2.temperature;
```

### 3. Pairing Start & End Events (Session Duration)
```sql
SELECT a1.machine_id,
       ROUND(AVG(a2.timestamp - a1.timestamp), 3) AS processing_time
FROM activity a1
JOIN activity a2
  ON a1.machine_id = a2.machine_id
 AND a1.process_id = a2.process_id
 AND a1.activity_type = 'start'
 AND a2.activity_type = 'end'
GROUP BY a1.machine_id;
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Tracing `Delete Duplicate Emails` (`Person(id, email)`) via Self-Join:
Rows: `(1, a@b.com)`, `(2, c@d.com)`, `(3, a@b.com)`

Condition: `DELETE p1 FROM Person p1 JOIN Person p2 ON p1.email = p2.email AND p1.id > p2.id`

| `p1` Row | `p2` Row | `p1.email = p2.email` AND `p1.id > p2.id`? | Action |
|----------|----------|--------------------------------------------|--------|
| `(1, a@b.com)` | `(3, a@b.com)` | `1 > 3` is False | Keep `(1, a@b.com)` |
| `(3, a@b.com)` | `(1, a@b.com)` | `3 > 1` is **True** | ❌ **Delete `(3, a@b.com)`!** |

---

## 💡 Conceptual Depth Progression

```text
Same-Table Row Comparison (Employee / Manager)
        ↓
Date Offset Self-Join (Yesterday vs Today)
        ↓
Pairing Event Rows (Start / End)
        ↓
Consecutive N-Row Streaks (Self-Join vs LAG/LEAD)
        ↓
Self-Join Deduplication (p1.id > p2.id)
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Problem Type | Self-Join vs Window Function (`LAG`/`LEAD`) | Why? |
|--------------|----------------------------------------------|------|
| **Compare strictly with previous row in sorted order** | **Prefer `LAG()` / `LEAD()`** | Single $O(N \log N)$ pass; handles missing dates/gaps accurately based on requirements. |
| **Compare with yesterday's calendar date (even if yesterday is missing)** | **Self-Join (`DATEDIFF = 1`)** | `LAG()` jumps over missing dates; Self-Join enforces exact 1-calendar-day difference! |
| **Symmetric pairs (`(A, B)` and `(B, A)` duplicate)** | **Self-Join with `a.id < b.id`** | Eliminates self-pairing `(A, A)` and reverse duplicates `(B, A)`. |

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
| 1 | Employees Earning More Than Their Managers | <a href="https://leetcode.com/problems/employees-earning-more-than-their-managers/" target="_blank">LeetCode 181</a> | Classic 1:N hierarchy self-join. |
| 2 | Rising Temperature | <a href="https://leetcode.com/problems/rising-temperature/" target="_blank">LeetCode 197</a> | Calendar date offset self-join (`DATEDIFF = 1`). |

### 2. Core (4 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 3 | Average Time of Process per Machine | <a href="https://leetcode.com/problems/average-time-of-process-per-machine/" target="_blank">LeetCode 1661</a> | Pairing `'start'` and `'end'` rows via self-join. |
| 4 | The Number of Employees Which Report to Each Employee | <a href="https://leetcode.com/problems/the-number-of-employees-which-report-to-each-employee/" target="_blank">LeetCode 1731</a> | Self-join + `GROUP BY` manager. |
| 5 | Delete Duplicate Emails | <a href="https://leetcode.com/problems/delete-duplicate-emails/" target="_blank">LeetCode 196</a> | Self-join `p1.id > p2.id` deletion. |
| 6 | Managers with at Least 5 Direct Reports | <a href="https://leetcode.com/problems/managers-with-at-least-5-direct-reports/" target="_blank">LeetCode 570</a> | Self-join + `HAVING COUNT(*) >= 5`. |

### 3. Advanced (2 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 7 | Consecutive Numbers | <a href="https://leetcode.com/problems/consecutive-numbers/" target="_blank">LeetCode 180</a> | 3-way self-join (`id + 1`, `id + 2`) vs `LEAD()`. |
| 8 | Exchange Seats | <a href="https://leetcode.com/problems/exchange-seats/" target="_blank">LeetCode 626</a> | Swapping adjacent IDs cleanly. |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | A `Weather` table skipped May 2nd (only May 1st and May 3rd exist). Your colleague used `LAG(temp)` to check if today is hotter than *yesterday* and got a bug. Why? | Medium | `LAG()` compared May 3rd to May 1st instead of May 2nd; Self-Join on `date - 1 day` handles gaps properly. |
| 10 | You want all unique pairs of coworkers in the same department from `employees`. Your self-join returns `(Alice, Bob)`, `(Bob, Alice)`, and `(Alice, Alice)`. Fix the `ON` clause. | Easy | Replace `e1.id != e2.id` with **`e1.id < e2.id`**. |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** `LAG()` looks at the previous *existing row*, not the previous *calendar day*. Use `JOIN weather prev ON curr.date = prev.date + 1`.
- **Scenario 10:** `e1.id < e2.id` prevents both self-matches (`id = id`) and mirrored duplicates (`(A, B)` and `(B, A)`).
</details>

---

## 🏆 Mastery Criteria

- [ ] Write clean Self-Joins with clear aliases (`emp`/`mgr`, `curr`/`prev`).
- [ ] Know when Self-Join beats `LAG()`/`LEAD()` (calendar gaps, event pairing) and vice versa.
- [ ] Eliminate symmetric duplicate pairs using `a.id < b.id`.

---

## ➡️ Next Step

Move to **[Pattern 03: Subqueries, Correlated Queries & CTEs](./Pattern-03-Subqueries-Correlated-Queries-and-CTEs.md)** to decompose multi-step logic cleanly and avoid $O(N^2)$ correlated traps!

