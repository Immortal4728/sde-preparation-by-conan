# Pattern 3: Locking, Deadlocks & MVCC

> Understand how databases let 1,000 readers read without blocking writers (**MVCC**), how to safely book the last concert seat (**Pessimistic vs Optimistic Locking**), and how to avoid **Deadlocks**.

---

## 🔍 Beginner Audit: Why Don't Readers Block Writers in Modern Databases?

In naive databases, if Txn A updated a row, Txn B couldn't even `SELECT` that row until Txn A finished!

- ✅ **MVCC (Multi-Version Concurrency Control):** Instead of overwriting rows in place, Postgres/MySQL keep **multiple versions** of a row tagged with transaction IDs (`xmin`/`xmax` or Undo log).
  - **Rule:** *"Readers never block writers, and writers never block readers."* Readers simply read the older consistent version from their snapshot!

---

## Core Technical Intuition — Pessimistic vs. Optimistic Locking & Deadlocks

Core mental model:

> **"High conflict (last ticket, hot bank account)? Lock early (`Pessimistic`: `SELECT FOR UPDATE`). Low conflict (user editing profile)? Check version at the end (`Optimistic`: `@Version`)."**

```text
1. PESSIMISTIC LOCKING (`SELECT ... FOR UPDATE`):
   Txn A: Read seat_id=1 + LOCK ROW ──► (Txn B WAITS here!) ──► Update & COMMIT (Unlock)

2. OPTIMISTIC LOCKING (`version` column):
   Txn A reads (bal=100, ver=5)    |  Txn B reads (bal=100, ver=5)
   Txn A updates ... WHERE ver=5   |  (Succeeds! ver becomes 6)
                                   |  Txn B updates ... WHERE ver=5 -> 0 rows updated! (Retry!)

3. DEADLOCK (Circular Wait):
   Txn A holds Lock(Row 1) ──wants──► Lock(Row 2)
   Txn B holds Lock(Row 2) ──wants──► Lock(Row 1)
   Fix: ALWAYS acquire locks in a CONSISTENT ORDER (smaller ID first: Row 1 then Row 2)!
```

### Lock Protocols & Deadlock Handling
- **Two-Phase Locking (2PL):** Every transaction has a **Growing Phase** (acquire locks, release none) followed by a **Shrinking Phase** (release locks, acquire none) — guarantees conflict serializability. **Strict 2PL** holds all Exclusive (`X`) locks until `COMMIT`/`ROLLBACK` to prevent cascading rollbacks!
- **Deadlock Handling:**
  1. **Detection:** Database builds a **Wait-For Graph** (`Txn A -> Txn B`); if a cycle exists, it kills the cheapest victim transaction (`ROLLBACK`).
  2. **Prevention:** Acquire locks in canonical sorted ID order (`ORDER BY id ASC FOR UPDATE`) or acquire all locks upfront.
  3. **Timeouts:** `lock_timeout` / `innodb_lock_wait_timeout` aborts a waiting query instead of hanging threads forever.

---

## 🛠️ Standard SQL Templates

### 1. Pessimistic Row Lock (`SELECT ... FOR UPDATE` + `SKIP LOCKED`)
```sql
BEGIN;
-- Locks the row so no other transaction can modify it until COMMIT/ROLLBACK
SELECT stock FROM products WHERE id = 101 FOR UPDATE;

-- Check stock >= 1 in app, then:
UPDATE products SET stock = stock - 1 WHERE id = 101;
COMMIT;

-- Bonus: Job Queue Workers! Skip rows already locked by other workers:
SELECT id, payload FROM jobs
WHERE status = 'PENDING'
ORDER BY created_at
LIMIT 1
FOR UPDATE SKIP LOCKED;
```

### 2. Optimistic Concurrency Control (`version` check)
```sql
-- Step 1: Read current state + version
SELECT id, balance, version FROM accounts WHERE id = 1; -- returns (1, 500, 3)

-- Step 2: Update ONLY if version hasn't changed since we read it!
UPDATE accounts
SET balance = balance - 100,
    version = version + 1
WHERE id = 1 AND version = 3 AND balance >= 100;
-- Check affected rows: if 0 -> someone else modified it! Retry or throw Conflict (409).
```

### 3. Deadlock-Safe Transfer (Canonical Lock Ordering)
```sql
-- Transfer between account_a and account_b:
-- ALWAYS lock smaller ID first! (If both A->B and B->A run concurrently, both lock min(A,B) first!)
SELECT id FROM accounts WHERE id IN (10, 25) ORDER BY id ASC FOR UPDATE;
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Tracing **Deadlock Prevention** when User 1 sends `10 -> 25` and User 2 sends `25 -> 10` simultaneously:

| Setup | Step 1 | Step 2 | Outcome |
|-------|--------|--------|---------|
| **❌ No Lock Ordering** | Txn 1 locks `10`; Txn 2 locks `25` | Txn 1 waits for `25`; Txn 2 waits for `10` | 💥 **DEADLOCK!** Engine aborts one txn. |
| **✅ Ordered Locking (`min` ID first)** | Txn 1 locks `10`; Txn 2 tries `10` and **waits** | Txn 1 locks `25`, finishes, `COMMIT`s | ✅ **Zero Deadlocks!** Txn 2 proceeds cleanly. |

---

## 💡 Conceptual Depth Progression

```text
Shared Locks (S) vs Exclusive Locks (X)
        ↓
MVCC (Why Readers Don't Block Writers)
        ↓
Pessimistic Locking (SELECT ... FOR UPDATE)
        ↓
Optimistic Locking (version column / Compare-And-Swap)
        ↓
FOR UPDATE SKIP LOCKED (Queue Pattern)
        ↓
Deadlock Detection & Prevention (Canonical Lock Ordering)
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Scenario | Correct Locking Strategy | Why? |
|----------|--------------------------|------|
| **Flash sale / Ticket booking (1,000 users fighting for 10 seats)** | **Pessimistic (`FOR UPDATE`) or Atomic Conditional `UPDATE`** | Optimistic locking would cause 990 failed retries under extreme contention! |
| **Normal CRUD (User editing their own document/profile)** | **Optimistic (`@Version` column)** | Conflicts are rare; zero DB row locks held during user think-time. |
| **Database-backed job queue (`workers` polling tasks)** | **`FOR UPDATE SKIP LOCKED`** | Prevents two workers from grabbing the same job without blocking each other. |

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
| 1 | Difference between **Shared (Read) Lock** and **Exclusive (Write) Lock**? | Lock Modes | Multiple S locks allowed; X lock blocks other X/S locks. |
| 2 | How does **MVCC** allow `SELECT` and `UPDATE` on the same row simultaneously without blocking? | MVCC | Versioned row snapshots (Undo log / tuple versions). |
| 3 | Contrast **Optimistic** vs **Pessimistic** locking with real-world examples. | Design Choice | Low-contention `version` retry vs high-contention `FOR UPDATE`. |

### 2. Core (3 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 4 | Design a **Ticketmaster Seat Booking** query so two users can never book the same seat. | `FOR UPDATE` | `SELECT * FROM seats WHERE id = ? AND status = 'FREE' FOR UPDATE` (or `UPDATE ... WHERE status = 'FREE'`). |
| 5 | Two concurrent transfers (`A -> B` and `B -> A`) keep crashing with `Deadlock found when trying to get lock`. Fix it! | Deadlock Fix | Lock rows in deterministic sorted PK order (`ORDER BY id ASC FOR UPDATE`). |
| 6 | What happens if you run `SELECT * FROM users WHERE email = 'x' FOR UPDATE` when `email` is **NOT** indexed? | Lock Escalation | Without an index, the DB scans & **locks the entire table** instead of 1 row! |

### 3. Advanced (2 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 7 | How does `FOR UPDATE SKIP LOCKED` let 20 worker threads pull jobs from a single SQL table safely? | High-Throughput Queues | Skips locked rows immediately instead of waiting. |
| 8 | What are **Gap Locks / Next-Key Locks** in MySQL InnoDB, and why can they cause unexpected deadlocks on non-existent rows? | InnoDB Internals | Locks index ranges between keys to stop Phantom inserts under `REPEATABLE READ`. |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | You added `SELECT ... FOR UPDATE` on `WHERE external_ref = 'ABC'` to lock just 1 order. Suddenly, ALL order updates across the entire system freeze! `external_ref` has no index. Why? | Hard | Unindexed `FOR UPDATE` scans every row and locks the **entire table**! Add an index on `external_ref`. |
| 10 | A microservice updates a `User` profile using JPA `@Version`. User A and User B open the edit page at the same time; User A saves first. What happens when User B clicks Save? | Easy-Medium | `UPDATE ... WHERE id=? AND version=1` matches `0` rows $\rightarrow$ `OptimisticLockException` (HTTP `409 Conflict`). |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** Row locks are placed on scanned index records. No index = full table scan = every row gets locked!
- **Scenario 10:** Optimistic locking catches stale writes cleanly via the `version` mismatch without holding DB locks while the user types.
</details>

---

## 🏆 Mastery Criteria

- [ ] Explain how MVCC decouples readers from writers.
- [ ] Choose confidently between Optimistic (`version`) and Pessimistic (`FOR UPDATE`) locking.
- [ ] Prevent deadlocks via canonical lock ordering and ensure `FOR UPDATE` filters use indexed columns.

---

## ➡️ Next Step

Move to **[Section 08: NoSQL & Scaling Fundamentals](../08-NoSQL-and-Scaling-Fundamentals/README.md)** to learn when relational databases hit scaling limits, SQL vs NoSQL trade-offs, Sharding, and Replication!

