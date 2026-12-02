# Pattern 1: ACID & WAL Logging

> Guarantee "All-or-Nothing" state transitions even if the server crashes, loses power, or throws an exception halfway through a multi-step operation.

---

## 🔍 Beginner Audit: Why Can't Two Separate SQL Statements Just Run Normally?

Consider transferring \$100 from Alice to Bob:
```sql
UPDATE accounts SET balance = balance - 100 WHERE id = 1; -- Step 1 succeeds
-- 💥 POWER CUT / EXCEPTION HERE!
UPDATE accounts SET balance = balance + 100 WHERE id = 2; -- Step 2 never runs!
```
- ❌ **Without a Transaction (Auto-Commit Mode):** Step 1 committed immediately; \$100 evaporated into thin air!
- ✅ **With a Transaction (`BEGIN ... COMMIT`):** If Step 2 fails or the server crashes, the database automatically **Rolls Back** Step 1 using the **Undo Log**, leaving Alice's balance untouched.

---

## Core Technical Intuition — The 4 Pillars of ACID & WAL

Core mental model:

> **"Write changes to the sequential Write-Ahead Log (WAL) FIRST before touching random data pages on disk."**

```text
    ACID PILLARS:
    ┌─────────────────────────────────────────────────────────────────────┐
    │ A - Atomicity   : All-or-nothing (via UNDO Log on ROLLBACK/crash)   │
    │ C - Consistency : DB invariants & constraints (FK, CHECK, balance)  │
    │ I - Isolation   : Concurrent txns don't corrupt each other          │
    │ D - Durability  : Once COMMIT returns OK, data survives power loss  │
    └─────────────────────────────────────────────────────────────────────┘

    WHY WAL (Write-Ahead Log) MAKES DURABILITY FAST:
    Random Data Page Write (slow disk seeks) ──► Buffered in RAM (Buffer Pool)
    Sequential Log Append (`fsync` to WAL)   ──► Fast disk append on COMMIT!
```

### Transaction Lifecycle States
```text
              ┌──► [ Partially Committed ] ──► [ Committed ]
              │        (Final stmt done)         (WAL fsynced)
[ Active ] ───┤
              │        (Error / Rollback)
              └──► [ Failed ] ──► [ Aborted ] (Undo applied; DB restored)
```

---

## 🛠️ Standard SQL Transaction Block

```sql
BEGIN; -- Start Transaction

UPDATE accounts SET balance = balance - 100 WHERE id = 1 AND balance >= 100;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

-- If everything valid:
COMMIT;
-- If application catches an error or balance check failed:
-- ROLLBACK;
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Tracing crash recovery using **WAL (Redo + Undo logs)**:

| Transaction State at Crash | What Is in WAL on Disk? | Recovery Engine Action on Restart |
|----------------------------|-------------------------|-----------------------------------|
| **Committed before crash**, dirty page NOT flushed to disk yet | Both changes + `COMMIT` record are in WAL | **REDO** changes from WAL $\rightarrow$ **Durability preserved!** |
| **Uncommitted at crash**, some dirty pages already flushed to disk | Changes exist in WAL, **NO `COMMIT` record** | **UNDO** changes using old values $\rightarrow$ **Atomicity preserved!** |

---

## 💡 Conceptual Depth Progression

```text
Auto-Commit Trap (Multi-Statement Failure)
        ↓
BEGIN / COMMIT / ROLLBACK Lifecycle
        ↓
ACID Definitions with Concrete Mechanisms
        ↓
Write-Ahead Logging (WAL): Redo vs Undo
        ↓
Application-Level Consistency vs DB-Level Constraints
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Misconception | Reality |
|---------------|---------|
| **"Consistency (C) in ACID is enforced automatically by SQL."** | Partly! DB enforces `PK/FK/UNIQUE/CHECK`, **but** business consistency (e.g., "total money across accounts stays constant") requires *your application logic* inside the transaction! |
| **"Durability means flushing the entire 100GB table file on every commit."** | No! Only the tiny sequential **WAL** record is `fsync`ed on commit; dirty heap pages flush asynchronously in the background. |
| **Long-running transactions calling external HTTP APIs inside `BEGIN...COMMIT`** | **Never do this!** External network calls inside a DB transaction hold DB locks and exhaust connection pools while waiting on slow APIs! |

---

## 📊 Difficulty Distribution

| Depth Tier | Count |
|------------|-------|
| **Foundation** | 3 |
| **Core** | 3 |
| **Advanced** | 2 |
| **Interview Recognition (Pattern Hidden)** | 2 |
| **Total** | **10** |

---

## 🎯 Question Progression (Curated 10-Question Set)

### 1. Foundation (3 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 1 | Explain **A, C, I, D** using a bank money-transfer example. | Fundamentals | Mapping each letter to a concrete failure mode. |
| 2 | What is **Atomicity**, and which log (Undo vs Redo) restores it on `ROLLBACK`? | Engine Basics | Undo log reverts uncommitted mutations. |
| 3 | What happens if an application crashes **after** `COMMIT` succeeds, before RAM pages flush to disk? | Durability | Redo log (WAL) replays committed changes on startup. |

### 2. Core (3 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 4 | Why is appending to a **WAL** vastly faster than updating table B+Tree pages directly on `COMMIT`? | Disk I/O | Sequential append vs random disk seeks across multiple pages. |
| 5 | Compare **ACID** (Relational DBs) vs **BASE** (Basically Available, Soft state, Eventual consistency in NoSQL). | Trade-offs | Strong immediate correctness vs distributed high availability. |
| 6 | If a `DELETE` statement fails on row 500 out of 1,000 due to a Foreign Key violation, what happens to rows 1–499? | Statement Atomicity | Rolled back cleanly (all-or-nothing). |

### 3. Advanced (2 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 7 | Why should you **NEVER** call a third-party payment gateway (Stripe/Razorpay HTTP call) *inside* a database `@Transactional` block? | Backend Architecture | Holding DB connections & row locks during unpredictable network latency crashes the DB pool! |
| 8 | What is a **Savepoint** (`SAVEPOINT sp1`) inside a transaction? | Granular Rollback | Partial rollback to a checkpoint without aborting the entire transaction. |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | Your Spring Boot `@Transactional` checkout method calls the Stripe API (`2 seconds`), then updates `orders`. Under 100 concurrent users, the entire site goes down with `HikariPool Connection is not available`! Why? | Medium-Hard | DB connections from the 10-connection pool are held idle for 2s each while waiting on HTTP I/O inside the transaction! |
| 10 | Two statements ran without `BEGIN`: first deducted stock, second crashed on an invalid coupon. Stock stayed deducted! Why didn't SQL roll back? | Easy | Default **Auto-Commit** committed statement 1 before statement 2 ran. |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** Move the HTTP API call *outside* `@Transactional`: reserve stock in Txn 1 (fast), call Stripe (outside txn), then confirm/compensate order in Txn 2 (fast).
- **Scenario 10:** Wrap dependent mutations in an explicit transaction (`BEGIN ... COMMIT`).
</details>

---

## 🏆 Mastery Criteria

- [ ] Explain each letter of ACID with a concrete failure scenario.
- [ ] Explain how WAL (Redo + Undo) achieves both speed and crash durability.
- [ ] Never put slow network calls inside an open DB transaction.

---

## ➡️ Next Step

Move to **[Pattern 02: Read Anomalies & Isolation Levels](./Pattern-02-Read-Anomalies-and-Isolation-Levels.md)** to master Dirty Reads, Non-Repeatable Reads, Phantom Reads, and the 4 Isolation Levels!

