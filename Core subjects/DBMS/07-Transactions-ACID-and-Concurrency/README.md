# 🔒 Transactions, ACID & Concurrency — Patterns & Fundamentals

> Every real backend bug involving lost money, oversold inventory, or deadlocked servers lives here. Master ACID, Isolation Levels, and MVCC/Locking to think like a production engineer.

---

## 📖 Essential Vocabulary (Read First!)

| Term | Meaning |
|------|---------|
| **Transaction** | Logical unit of work (`BEGIN ... COMMIT / ROLLBACK`) — all succeed or all fail |
| **WAL (Write-Ahead Log)** | Append-only crash recovery log written to disk *before* data pages are modified |
| **Dirty Read** | Reading uncommitted changes from another transaction (that might later `ROLLBACK`) |
| **Non-Repeatable Read** | Re-reading the **same row** inside 1 transaction gives a *different value* because another txn committed an `UPDATE` |
| **Phantom Read** | Re-running a **range query** inside 1 transaction returns *new/missing rows* because another txn committed an `INSERT`/`DELETE` |
| **Lost Update** | Two txns read `balance = 100`, both add `50`, both write `150` (instead of `200`)! |
| **MVCC** | Multi-Version Concurrency Control — readers see a consistent snapshot without blocking writers! |

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: ACID & WAL Logging](./Pattern-01-ACID-and-WAL-Logging.md) | Atomicity, Consistency, Isolation, Durability, crash recovery | *"How does the DB guarantee money doesn't vanish if power fails mid-transfer?"* |
| [Pattern 02: Read Anomalies & Isolation Levels](./Pattern-02-Read-Anomalies-and-Isolation-Levels.md) | Dirty/Non-Repeatable/Phantom reads, 4 ANSI isolation levels | *"What concurrency bugs can happen at `READ COMMITTED` vs `REPEATABLE READ`?"* |
| [Pattern 03: Locking, Deadlocks & MVCC](./Pattern-03-Locking-Deadlocks-and-MVCC.md) | Optimistic vs Pessimistic locking, `SELECT ... FOR UPDATE`, Deadlocks | *"How do I prevent overselling inventory or lost updates safely without freezing the DB?"* |

