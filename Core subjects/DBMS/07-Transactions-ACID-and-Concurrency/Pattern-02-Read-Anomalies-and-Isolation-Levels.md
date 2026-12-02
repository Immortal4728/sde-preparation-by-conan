# Pattern 2: Read Anomalies & Isolation Levels

> Know exactly what concurrent transactions can see of each other's work—and why `READ COMMITTED` vs `REPEATABLE READ` vs `SERIALIZABLE` exists.

---

## 🔍 Beginner Audit: What Does Isolation ("I" in ACID) Actually Protect Against?

Suppose Transaction 1 is reading an account balance while Transaction 2 is modifying it at the same millisecond. Without proper isolation, 3 classic anomalies happen:

1. **Dirty Read:** Txn 1 reads data modified by Txn 2 **before** Txn 2 commits. Txn 2 then `ROLLBACK`s—Txn 1 acted on data that **never existed**!
2. **Non-Repeatable Read:** Txn 1 reads `balance = 100`. Txn 2 updates `balance = 200` and **commits**. Txn 1 reads the same row again and sees `200`! (Same row changed mid-transaction).
3. **Phantom Read:** Txn 1 runs `SELECT COUNT(*) FROM orders WHERE amt > 50` (gets `5`). Txn 2 **inserts** a new `$100` order and **commits**. Txn 1 re-runs the query and gets `6`! (New rows appeared!).

---

## Core Technical Intuition — The 4 ANSI Isolation Levels

Core mental model:

> **"Higher isolation = fewer concurrency bugs, lower throughput. Pick the lowest level that prevents the bug your business logic cannot tolerate."**

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Notes |
|-----------------|:----------:|:-------------------:|:------------:|-------|
| **1. `READ UNCOMMITTED`** | ⚠️ Possible | ⚠️ Possible | ⚠️ Possible | Almost never used |
| **2. `READ COMMITTED`** | ✅ Prevented | ⚠️ Possible | ⚠️ Possible | **Postgres & Oracle Default** |
| **3. `REPEATABLE READ`** | ✅ Prevented | ✅ Prevented | ⚠️ Possible* | **MySQL InnoDB Default** *(InnoDB also prevents Phantoms via Next-Key Locks; Postgres prevents them via MVCC snapshots!)* |
| **4. `SERIALIZABLE`** | ✅ Prevented | ✅ Prevented | ✅ Prevented | Strictest; behaves as if txns ran one-by-one |

---

## 🛠️ Standard SQL Isolation Setup

```sql
-- Check or set isolation level for a transaction (Postgres / MySQL)
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

BEGIN;
SELECT balance FROM accounts WHERE id = 1; -- Snapshot taken here (in REPEATABLE READ)
-- Even if another txn updates & commits id=1 right now,
-- reading id=1 again inside this txn still returns the consistent snapshot!
SELECT balance FROM accounts WHERE id = 1;
COMMIT;
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Tracing **Non-Repeatable Read** at `READ COMMITTED` vs `REPEATABLE READ`:

| Time | Txn A (`READ COMMITTED`) | Txn A (`REPEATABLE READ`) | Txn B |
|------|--------------------------|---------------------------|-------|
| `t1` | `BEGIN;` | `BEGIN;` | |
| `t2` | `SELECT bal` $\rightarrow$ **`100`** | `SELECT bal` $\rightarrow$ **`100`** | `BEGIN;` |
| `t3` | | | `UPDATE bal = 500; COMMIT;` |
| `t4` | `SELECT bal` $\rightarrow$ **`500`** ⚠️ *(Changed!)* | `SELECT bal` $\rightarrow$ **`100`** ✅ *(Snapshot!)* | |

---

## 💡 Conceptual Depth Progression

```text
3 Read Anomalies (Dirty, Non-Repeatable, Phantom)
        ↓
4 Isolation Levels Matrix
        ↓
Default Levels (Postgres: READ COMMITTED vs MySQL: REPEATABLE READ)
        ↓
Lost Update Anomaly (Why REPEATABLE READ in Postgres still fails Lost Update!)
        ↓
Write Skew Anomaly (Doctor On-Call Problem under Snapshot Isolation)
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Trap / Misconception | Reality | Fix |
|----------------------|---------|-----|
| **"I set `REPEATABLE READ`, so Lost Updates (`balance = balance - 10`) are impossible!"** | **False in `READ COMMITTED`!** And under Postgres `REPEATABLE READ` (Snapshot Isolation), concurrent updates to the same row throw a **serialization error** (you must retry!), whereas MySQL allows one txn to overwrite unless locked! | Use atomic SQL (`SET bal = bal - 10 WHERE bal >= 10`), `SELECT ... FOR UPDATE`, or Optimistic Locking (`version`). |
| **"Just use `SERIALIZABLE` everywhere!"** | Severe throughput drop + frequent `SerializationFailure` retries under contention. | Use `READ COMMITTED` / `REPEATABLE READ` + targeted row locking for hot rows. |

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
| 1 | Draw the 4×3 Isolation Level vs Anomaly matrix from memory. | Fundamentals | Dirty, Non-Repeatable, Phantom rules. |
| 2 | Contrast **Non-Repeatable Read** vs **Phantom Read**. | Subtle Distinction | Existing row *updated* vs new row *inserted/deleted* matching a `WHERE` range. |
| 3 | What are the default isolation levels of **PostgreSQL** and **MySQL (InnoDB)**? | Engine Defaults | `READ COMMITTED` (Postgres) vs `REPEATABLE READ` (MySQL). |

### 2. Core (3 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 4 | Trace a **Lost Update** bug when two API requests read `stock = 1`, check `if (stock > 0)`, and both write `stock = 0`. | Concurrency Bug | Why `READ COMMITTED` doesn't prevent Lost Updates. |
| 5 | Why does `REPEATABLE READ` in MySQL InnoDB prevent Phantom Reads in most queries? | Engine Internals | MVCC snapshots for consistent reads + Next-Key (Gap) locks for locking reads. |
| 6 | If a bank report runs two `SELECT SUM(balance)` queries inside one transaction at `READ COMMITTED`, why might total money appear wrong mid-transfer? | Reporting Bug | Half-committed transfers between queries; needs `REPEATABLE READ` snapshot. |

### 3. Advanced (2 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 7 | Explain the **Write Skew** anomaly ("2 doctors on-call: both check `count >= 2`, both sign off at the same time, leaving 0 doctors!"). | Snapshot Limits | Occurs even under Snapshot Isolation (`REPEATABLE READ`) because they update *different* rows! Requires `SERIALIZABLE` or table/parent lock. |
| 8 | Why does Postgres throw `ERROR: could not serialize access due to concurrent update` under `REPEATABLE READ`? | First-Committer-Wins | Snapshot Isolation cannot let Txn B overwrite a row updated after Txn B's snapshot started—app must retry! |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | Two users simultaneously apply the same single-use promo code. Both requests run at `READ COMMITTED`: both see `is_used = false`, then both update `is_used = true` and grant the discount! How do you fix it? | Medium | Isolation alone (`READ COMMITTED`) didn't lock the row; use `UPDATE promos SET is_used = true WHERE code = ? AND is_used = false` (check affected rows = 1) or `FOR UPDATE`. |
| 10 | Your end-of-day audit script opens a transaction, queries `orders` total, then queries `payments` total 2 seconds later—and they don't match by \$500! What isolation level fixes this? | Easy-Medium | `REPEATABLE READ` gives the entire transaction a single frozen point-in-time snapshot! |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** Atomic conditional update (`UPDATE ... WHERE is_used = false`) or `SELECT ... FOR UPDATE` serializes access to that promo row.
- **Scenario 10:** At `READ COMMITTED`, each `SELECT` gets a fresh snapshot, so new orders committed during those 2 seconds appear in query #2! Switch the reporting transaction to `REPEATABLE READ`.
</details>

---

## 🏆 Mastery Criteria

- [ ] Explain Dirty, Non-Repeatable, Phantom Reads, and Lost Updates with exact timelines.
- [ ] Recall the 4 Isolation Levels and Postgres vs MySQL defaults.
- [ ] Explain why `READ COMMITTED` / `REPEATABLE READ` still require locking or atomic updates to prevent Lost Updates / Write Skew.

---

## ➡️ Next Step

Move to **[Pattern 03: Locking, Deadlocks & MVCC](./Pattern-03-Locking-Deadlocks-and-MVCC.md)** to master Pessimistic vs Optimistic locking, `SELECT FOR UPDATE`, and preventing Deadlocks!

