# Pattern 2: Running Totals, Moving Windows & `LAG`/`LEAD`

> Compute cumulative sums, sliding 7-day averages, and consecutive streaks in a single pass—without expensive Self-Joins or application-level loops.

---

## 🔍 Beginner Audit: The Default Window Frame Trap!

Watch what happens when you write `SUM(amount) OVER (ORDER BY order_date)` when **two rows have the same `order_date`**:

- ❌ **Surprise Behavior:** By default in SQL, `ORDER BY` uses **`RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`**. If two rows share `2026-01-05`, SQL adds **BOTH** into the running total on *both* rows (peer ties are grouped together!).
- ✅ **Explicit Row-by-Row Running Total:** Always specify **`ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`** when you want strict row-by-row accumulation!

---

## Core Technical Intuition — Frame Bounds & Neighbor Offsets

Core mental model:

> **"Does my row need a neighbor (`LAG`/`LEAD`), a cumulative prefix (`UNBOUNDED PRECEDING`), or a fixed sliding window (`ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`)?"**

```text
Sliding / Running Frame Visualization:

Rows:   [ Day 1 ] [ Day 2 ] [ Day 3 ] [ Day 4 ] [ Day 5 ]
           ▲                   ▲         ▲
           │                   │         └── CURRENT ROW
           │                   └── LAG(val, 1)
           └── UNBOUNDED PRECEDING ──────► Running SUM / AVG
```

---

## 🛠️ Standard SQL Templates

### 1. Cumulative Running Total (Row-by-Row)
```sql
SELECT
    turn,
    person_name,
    SUM(weight) OVER (
        ORDER BY turn
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_weight
FROM queue;
```

### 2. Moving 7-Row / 7-Day Window Average
```sql
SELECT
    visited_on,
    SUM(daily_amt) OVER (ORDER BY visited_on ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS amount,
    ROUND(AVG(daily_amt) OVER (ORDER BY visited_on ROWS BETWEEN 6 PRECEDING AND CURRENT ROW), 2) AS avg_amt
FROM daily_totals;
```

### 3. Neighbor Comparison (`LAG` & `LEAD`)
```sql
SELECT
    id,
    num,
    LAG(num, 1)  OVER (ORDER BY id) AS prev_num,
    LEAD(num, 1) OVER (ORDER BY id) AS next_num
FROM logs;
```

### 4. Gap-and-Islands Streak Trick (`id - ROW_NUMBER()`)
```sql
-- Consecutive IDs share the SAME (id - ROW_NUMBER()) difference!
WITH grouped AS (
    SELECT id, visit_date, people,
           id - ROW_NUMBER() OVER (ORDER BY id) AS island_id
    FROM stadium
    WHERE people >= 100
)
SELECT id, visit_date, people
FROM (
    SELECT *, COUNT(*) OVER (PARTITION BY island_id) AS streak_len
    FROM grouped
) t
WHERE streak_len >= 3;
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Tracing the **Gap-and-Islands** trick on `stadium` rows with `people >= 100` (`ids = [2, 3, 5, 6, 7]`):

| `id` | `ROW_NUMBER()` | `island_id = id - ROW_NUMBER()` | Streak Group |
|------|----------------|----------------------------------|--------------|
| `2` | `1` | `2 - 1 = 1` | Island `1` (length 2) |
| `3` | `2` | `3 - 2 = 1` | Island `1` (length 2) |
| `5` | `3` | `5 - 3 = 2` | Island `2` (**length 3** ✅) |
| `6` | `4` | `6 - 4 = 2` | Island `2` (**length 3** ✅) |
| `7` | `5` | `7 - 5 = 2` | Island `2` (**length 3** ✅) |

---

## 💡 Conceptual Depth Progression

```text
LAG() and LEAD() (Neighbor Lookups)
        ↓
SUM() / AVG() OVER (ORDER BY ...) (Running Totals)
        ↓
ROWS vs RANGE Frame Trap (Tied Dates)
        ↓
Sliding Windows (N PRECEDING AND CURRENT ROW)
        ↓
Window Aggregates Without Collapsing (COUNT(*) OVER ())
        ↓
Gap-and-Islands (val - ROW_NUMBER())
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Requirement | `ROWS` vs `RANGE` | Why? |
|-------------|-------------------|------|
| **Strict last 7 rows (assuming 1 row per day)** | `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` | Counts physical rows. |
| **Last 7 calendar days even if some days are missing** | `RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW` | Looks at value intervals rather than row count. |
| **Percent of total (`amount / SUM(amount) OVER ()`)** | `OVER ()` (empty!) | Empty `OVER ()` computes the grand total across the entire filtered result without `GROUP BY`. |

---

## 📊 Difficulty Distribution

| Depth Tier | Count |
|------------|-------|
| **Foundation** | 2 |
| **Core** | 3 |
| **Advanced** | 3 |
| **Interview Recognition (Pattern Hidden)** | 2 |
| **Total** | **10** |

---

## 🎯 Question Progression (Curated 10-Question Set)

### 1. Foundation (2 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 1 | Consecutive Numbers | <a href="https://leetcode.com/problems/consecutive-numbers/" target="_blank">LeetCode 180</a> | `LAG(num, 1)` & `LEAD(num, 1)` streak check. |
| 2 | Compute each employee's salary as a percentage of their department's total payroll. | Analytical SQL | `salary * 100.0 / SUM(salary) OVER (PARTITION BY dept_id)`. |

### 2. Core (3 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 3 | Last Person to Fit in the Bus | <a href="https://leetcode.com/problems/last-person-to-fit-in-the-bus/" target="_blank">LeetCode 1204</a> | Running sum `SUM(weight) OVER (ORDER BY turn)` + `<= 1000`. |
| 4 | Restaurant Growth | <a href="https://leetcode.com/problems/restaurant-growth/" target="_blank">LeetCode 1321</a> | 7-day moving sum & average (remember to aggregate per day first!). |
| 5 | Investments in 2016 | <a href="https://leetcode.com/problems/investments-in-2016/" target="_blank">LeetCode 585</a> | `COUNT(*) OVER (PARTITION BY ...)` without collapsing rows. |

### 3. Advanced (3 Questions)
| # | Problem | Link / Focus | Target Skill |
|---|---------|--------------|--------------|
| 6 | Human Traffic of Stadium | <a href="https://leetcode.com/problems/human-traffic-of-stadium/" target="_blank">LeetCode 601</a> | Gap-and-Islands (`id - ROW_NUMBER()`) for streaks $\ge 3$. |
| 7 | Find active user login streaks of 5+ consecutive calendar days (given `user_id, login_date` with possible duplicate logins per day). | Gap-and-Islands | Deduplicate `(user_id, login_date)` first, then `login_date - ROW_NUMBER() * INTERVAL '1 day'`. |
| 8 | Compute Month-over-Month (MoM) revenue growth % from an `orders` table. | Business Analytics | Monthly CTE + `LAG(rev)` + `NULLIF(..., 0)`. |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | You wrote `AVG(amount) OVER (ORDER BY visit_date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)` directly on `customers` table, where 3 customers visited on Monday. Why is your 7-day average wrong? | Medium | Sliding `ROWS` counted 7 *customers*, not 7 *days*! Must `GROUP BY visit_date` in a CTE first. |
| 10 | Two transactions share the exact same timestamp `10:00:00`. `SUM(amt) OVER (ORDER BY ts)` gave the same total for both rows instead of stepping up one by one. Why? | Medium | Default frame with `ORDER BY` is `RANGE`, not `ROWS`! |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** Always aggregate to the required grain (1 row per day) in a CTE before applying `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`.
- **Scenario 10:** Add `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` (and include `id` in `ORDER BY ts, id`).
</details>

---

## 🏆 Mastery Criteria

- [ ] Explain the difference between `ROWS` and `RANGE` in window frames.
- [ ] Use `LAG()`/`LEAD()` cleanly without self-joins when comparing sequential rows.
- [ ] Solve Gap-and-Islands consecutive streak problems using `id - ROW_NUMBER()`.

---

## ➡️ Next Step

Move to **[Section 06: Indexing & Query Optimization](../06-Indexing-and-Query-Optimization/README.md)** to look inside the storage engine and understand why queries go from 10 seconds to 2 milliseconds!

