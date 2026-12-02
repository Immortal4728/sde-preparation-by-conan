# ⚡ Indexing & Query Optimization — Patterns & Fundamentals

> Writing correct SQL is only half the job. In production and SDE-1 interviews, you must know **how the database finds rows on disk**, why queries become $O(N)$ Full Table Scans, and how B-Trees turn them into $O(\log N)$ lookups.

---

## 📖 Essential Vocabulary (Read First!)

| Term | Meaning |
|------|---------|
| **Full Table Scan (Seq Scan)** | Reading every single page/row on disk ($O(N)$) |
| **B-Tree (B+Tree) Index** | Balanced tree stored in sorted order on disk ($O(\log N)$ lookups & range scans) |
| **Clustered Index** | Determines the **physical order** of rows on disk (usually the Primary Key; max **1** per table) |
| **Non-Clustered (Secondary) Index** | Separate sorted lookup structure pointing back to the row / PK |
| **Composite Index** | Single index built over multiple columns `(col_a, col_b, col_c)` |
| **Covering Index** | Index that already contains all columns requested by `SELECT`, avoiding table heap lookup! |
| **SARGable Query** | **S**earch **ARG**ument-**able** — `WHERE` predicate written so the index CAN be used |

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: B-Tree Internals & Clustered vs Non-Clustered](./Pattern-01-B-Tree-Internals-and-Clustered-vs-NonClustered.md) | How B+Trees work, Clustered vs Secondary lookup cost, read/write trade-off | *"How does an index physically find my row, and what is the cost of adding too many indexes?"* |
| [Pattern 02: Composite Indexes & Leftmost Prefix](./Pattern-02-Composite-Indexes-and-Leftmost-Prefix.md) | Column order rules, equality before range, cardinality | *"In what exact order should I put columns in `CREATE INDEX (a, b, c)`?"* |
| [Pattern 03: Covering Indexes, `EXPLAIN` & SARGable Queries](./Pattern-03-Covering-Indexes-EXPLAIN-and-SARGable-Queries.md) | Why `YEAR(col)` or `LIKE '%abc'` kills indexes, reading `EXPLAIN ANALYZE` | *"Why is my query ignoring an index I already created?"* |

