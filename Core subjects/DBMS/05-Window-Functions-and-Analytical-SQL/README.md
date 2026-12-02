# 🪟 Window Functions & Analytical SQL — Patterns & Fundamentals

> `GROUP BY` squashes rows together. Window Functions (`OVER (...)`) let you compute rankings, running totals, and neighbor comparisons **while keeping every original row intact.**

---

## 📖 Essential Vocabulary (Read First!)

| Clause / Function | Meaning |
|-------------------|---------|
| **`OVER (...)`** | Defines the "window" of rows visible to the current row |
| **`PARTITION BY col`** | Splits rows into independent groups (like `GROUP BY`, without collapsing rows!) |
| **`ORDER BY col`** | Sets the sequence inside each partition (required for ranking, `LAG`/`LEAD`, running sums) |
| **`ROW_NUMBER()`** | Strict `1, 2, 3, 4` (no ties—breaks ties arbitrarily) |
| **`RANK()`** | `1, 2, 2, 4` (ties get same rank, **skips** `3`) |
| **`DENSE_RANK()`** | `1, 2, 2, 3` (ties get same rank, **no gaps**) |
| **`LAG(col, k)` / `LEAD(col, k)`** | Look `k` rows backward / forward in the partition |
| **`ROWS BETWEEN ...`** | Frame clause controlling exact window boundaries (e.g., `6 PRECEDING AND CURRENT ROW`) |

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: Ranking & Top-N Per Group](./Pattern-01-Ranking-Top-N-Per-Group.md) | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, ties vs unique top-N | *"How do I pick the Top K records inside EACH department/category?"* |
| [Pattern 02: Running Totals, Moving Windows & `LAG`/`LEAD`](./Pattern-02-Running-Totals-Moving-Windows-and-Lead-Lag.md) | Cumulative sums, moving averages, gap-and-island streaks, `LAG`/`LEAD` | *"How do I compute running state or compare adjacent rows without a Self-Join?"* |

