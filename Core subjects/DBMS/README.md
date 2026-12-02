# 🗄️ SDE-1 DBMS & SQL Roadmap

You don't become good at databases by memorizing definitions and random SQL queries.
You become good by learning to **model data cleanly, trace how queries execute, find the bottleneck, and reason about concurrency under load.**

**A pattern-first roadmap for mastering DBMS internals, SQL problem-solving, and schema design under SDE-1 interview pressure.**

---

## The Path

| | Section | Focus |
|---|---|---|
| 01 | [Relational Model & Keys](./01-Relational-Model-and-Keys/) | Foundation: Keys, Constraints, ER Modeling |
| 02 | [Normalization & Schema Design](./02-Normalization-and-Schema-Design/) | Anomalies, 1NF–BCNF, Denormalization |
| 03 | [SQL Foundations & Execution Order](./03-SQL-Foundations-and-Execution-Order/) | Execution Pipeline, NULLs, Grouping |
| 04 | [Joins, Subqueries & CTEs](./04-Joins-Subqueries-and-CTEs/) | Multi-table Relationships & Hierarchy |
| 05 | [Window Functions & Analytical SQL](./05-Window-Functions-and-Analytical-SQL/) | Ranking, Top-N per Group, Running State |
| 06 | [Indexing & Query Optimization](./06-Indexing-and-Query-Optimization/) | B-Trees, Composite Indexes, EXPLAIN |
| 07 | [Transactions, ACID & Concurrency](./07-Transactions-ACID-and-Concurrency/) | Isolation Levels, Locks, Deadlocks, MVCC |
| 08 | [NoSQL & Scaling Fundamentals](./08-NoSQL-and-Scaling-Fundamentals/) | SQL vs NoSQL, CAP, Sharding, Replication |

**8 sections. One path. No filler.**

---

You start by learning why tables are structured the way they are.

Then you learn how SQL actually evaluates data step by step.

Then you learn how queries scan, index, lock, and scale in production.

Eventually, the labels disappear.

A real-world problem arrives.
A slow query hits production.
An interview asks for a schema or an analytical SQL query.

You read it.
Trace the data flow.
Find the bottleneck (full table scan, missing index, lock contention, bad schema).
Choose the right design or query pattern.
Optimize.
Write it cleanly.
Explain the trade-offs.

That's the skill this roadmap is building.

---

## The System

**📚 DBMS & SQL Curriculum** — this repository  
Learn the concepts, the internal mechanics, and the SQL/design patterns.

**⚡ Query Optimization & Schema Design** — [How to design schemas and optimize queries](./interview-execution/HOW-TO-DESIGN-AND-OPTIMIZE-SQL.md)  
Learn why queries are slow or schemas break, and how to fix them systematically.

**🎯 Interview Execution** — [Deploy everything under interview conditions](./interview-execution/README.md)  
Learn to perform when the interviewer asks live SQL, schema design, or concurrency questions.

These are supporting layers. Not additional DBMS sections.

---

## The Loop

```
Understand → Model → Trace → Spot Bottleneck → Optimize → Write SQL → Explain → Transfer
```

Blank SQL editor. Zero memorized definitions. Pure first-principles reasoning.

---

> **The syllabus ends here. The real work begins here.**

8 sections · SDE-1 focused · Pattern first

