# 🔗 Joins, Subqueries & CTEs — Patterns & Fundamentals

> Real-world data lives across normalized tables. Master how tables combine (and how `LEFT JOIN` + `WHERE` traps happen) to write rock-solid multi-table SQL.

---

## 📖 Essential Vocabulary (Read First!)

| Join Type | What Survives? | Unmatched Row Values |
|-----------|---------------|----------------------|
| **`INNER JOIN`** | Only rows with matches in **both** tables | None (dropped) |
| **`LEFT JOIN`** | **All** rows from Left table + matching Right rows | Right columns become `NULL` |
| **`RIGHT JOIN`** | **All** rows from Right table + matching Left rows | Left columns become `NULL` |
| **`FULL OUTER JOIN`** | **All** rows from both tables | Missing side becomes `NULL` |
| **`CROSS JOIN`** | Cartesian product ($M \times N$ rows) | Every pair combined |
| **`SELF JOIN`** | Table joined with **itself** (using two aliases) | Depends on `INNER` / `LEFT` |

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: Join Mechanics & Set Operations](./Pattern-01-Join-Mechanics-and-Set-Operations.md) | `INNER`/`LEFT`/`CROSS`, the `WHERE` kills `LEFT JOIN` trap, `UNION` vs `UNION ALL` | *"Which rows must survive even without a match, and how do I filter without accidentally dropping them?"* |
| [Pattern 02: Self-Joins & Hierarchical Data](./Pattern-02-Self-Joins-and-Hierarchical-Data.md) | Comparing rows within the same table, manager trees, consecutive dates | *"Do I need to compare one row in a table against another row in the same table?"* |
| [Pattern 03: Subqueries, Correlated Queries & CTEs](./Pattern-03-Subqueries-Correlated-Queries-and-CTEs.md) | `WITH` CTEs, `EXISTS` vs `IN`, correlated vs non-correlated, recursive CTEs | *"Can I break this multi-step query into readable building blocks?"* |

