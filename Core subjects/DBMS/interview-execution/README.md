# 🎯 DBMS Interview Execution System

> **The DBMS curriculum is complete. This folder is about deploying it under live interview pressure.**

---

## What This Folder Contains

| File | Purpose |
|---|---|
| [HOW-TO-DESIGN-AND-OPTIMIZE-SQL.md](./HOW-TO-DESIGN-AND-OPTIMIZE-SQL.md) | Systematic loop for fixing slow queries & designing clean schemas |
| [interview-execution.md](./interview-execution.md) | Step-by-step SDE-1 live interview playbook & revision modes |

---

## The Core Problem This Solves

In SDE-1 interviews, DBMS isn't tested via textbook definitions alone. Interviewers test **3 live modes**:

1. **Live SQL Coding:** *"Write a query to find the top 2 products per category by revenue, excluding cancelled orders."*
2. **Schema Design (ER Modeling):** *"Design the database tables for BookMyShow / Splitwise / Uber."*
3. **Production Debugging & Concurrency:** *"This query takes 12 seconds on 10M rows"* or *"Two users booked the same seat—why?"*

---

## The Mental Process (Summary)

```text
Question Received (SQL / Schema / Concurrency)
      ↓
Clarify (Edge cases: NULLs? Ties? Scale / Read-Write Ratio?)
      ↓
Identify the Pattern (Join? Window? Composite Index? Isolation/Lock?)
      ↓
Watch the Classic Traps (NULLs in NOT IN, WHERE killing LEFT JOIN, Unindexed FK)
      ↓
Write Clean Solution / Schema
      ↓
Dry Run on 3–4 Sample Rows (Including ties & NULLs!)
      ↓
Optimize & Explain Complexity / Trade-offs (Seq Scan -> Index Scan -> Covering)
```

---

## Relationship to the DBMS Curriculum

| Section | Core Focus |
|---|---|
| [01 — Relational Model & Keys](../01-Relational-Model-and-Keys/) | PK, FK, Candidate Keys, 1:1 / 1:N / M:N |
| [02 — Normalization & Schema Design](../02-Normalization-and-Schema-Design/) | 1NF–3NF, BCNF, Denormalization |
| [03 — SQL Foundations & Execution Order](../03-SQL-Foundations-and-Execution-Order/) | Execution Pipeline, `NULL`s, `GROUP BY`, `HAVING` |
| [04 — Joins, Subqueries & CTEs](../04-Joins-Subqueries-and-CTEs/) | `LEFT JOIN`, Self-Joins, `EXISTS`, CTEs |
| [05 — Window Functions & Analytical SQL](../05-Window-Functions-and-Analytical-SQL/) | `ROW_NUMBER`, `DENSE_RANK`, `LAG`/`LEAD`, Frames |
| [06 — Indexing & Query Optimization](../06-Indexing-and-Query-Optimization/) | B+Tree, Leftmost Prefix, Covering, SARGable, `EXPLAIN` |
| [07 — Transactions, ACID & Concurrency](../07-Transactions-ACID-and-Concurrency/) | WAL, Isolation Levels, `FOR UPDATE`, Optimistic Locking, Deadlocks |
| [08 — NoSQL & Scaling Fundamentals](../08-NoSQL-and-Scaling-Fundamentals/) | SQL vs NoSQL, CAP, Replicas, Partitioning, Sharding |

---

*The interview is not a test of memorized SQL keywords. It is a test of whether you can trace how data is stored, filtered, joined, indexed, and locked.*

