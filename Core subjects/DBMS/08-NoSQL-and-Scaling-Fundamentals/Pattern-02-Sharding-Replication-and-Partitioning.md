# Pattern 2: Sharding, Replication & Partitioning

> Know the exact ladder for scaling a database from 100 users to 100 million users—without jumping to Sharding before you actually need it.

---

## 🔍 Beginner Audit: Scaling Ladder (Don't Jump to Sharding on Day 1!)

When a database gets slow, beginners immediately say *"Shard it!"* — in reality, sharding introduces cross-shard joins, distributed transactions, and operational pain. Always climb the ladder in order:

1. **Indexes & Query Fixes** (Fixes 80% of slow DBs!)
2. **Caching (Redis)** (Stops repeated identical reads from hitting the DB)
3. **Vertical Scaling** (More RAM so hot B+Trees fit in Buffer Pool)
4. **Read Replicas** (Scales `SELECT`s horizontally across multiple nodes)
5. **Table Partitioning** (Splits giant tables by date/range on 1 server)
6. **Horizontal Sharding** (Last resort: splits writes/storage across multiple servers!)

---

## Core Technical Intuition — Replication vs. Partitioning vs. Sharding

Core mental model:

> **"Replication copies the SAME data to scale READS. Partitioning splits ONE table inside ONE server. Sharding splits data across DIFFERENT servers to scale WRITES."**

```text
1. MASTER-REPLICA REPLICATION (Scales READS):
   App Writes ──► [ Primary DB ] ──(async WAL stream)──► [ Read Replica 1 ] ◄── App Reads
                                 └─────────────────────► [ Read Replica 2 ] ◄── App Reads

2. TABLE PARTITIONING (Same Server, Smaller B+Trees):
   orders (1B rows) ──► orders_2024 | orders_2025 | orders_2026 (Query on 2026 skips 2024/2025!)

3. HORIZONTAL SHARDING (Multiple Servers, Scales WRITES):
   hash(user_id) % 3:
     ├── 0 ──► [ Shard 0 Server ]
     ├── 1 ──► [ Shard 1 Server ]
     └── 2 ──► [ Shard 2 Server ]
```

---

## 🛠️ Key Production Patterns

### 1. Fixing Replication Lag ("Read-Your-Own-Writes")
If a user updates their profile (hits Primary) and immediately redirects to view their profile (hits Replica), they might see old data due to replication lag!
- **Fix:** Route the user's reads **to Primary for a few seconds** after they perform a write (or read-your-own-writes from cache/Primary).

### 2. Connection Pooling (Why You Need HikariCP)
Opening a fresh TCP + TLS + DB process/auth connection per HTTP request takes **20–50ms** and crashes Postgres at ~500 connections!
- **Fix:** Use a **Connection Pool** (e.g., **HikariCP** in Spring Boot) that keeps 10–30 warm connections open and hands them out to app threads in microseconds.

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Choosing a **Shard Key** for a multi-tenant SaaS `orders` table:

| Candidate Shard Key | Distribution | Problem if Chosen? | Verdict |
|---------------------|-------------|--------------------|---------|
| `country` | `'US'` gets 70% of traffic, `'IN'` 25%, `'UK'` 5% | ❌ **Hotspot / Celebrity Shard!** Shard 1 melts while others sit idle. | Bad |
| `order_id` (random) | Evenly spread | ⚠️ Query *"Show all orders for `user_id = 42`"* must scatter-gather across **ALL shards**! | Mixed |
| `user_id` | High cardinality, even spread | ✅ Single user's orders all live on 1 shard (no cross-shard query for user feeds!). | **Great!** |

---

## 💡 Conceptual Depth Progression

```text
Vertical vs Horizontal Scaling
        ↓
Read Replicas & Replication Lag (Read-Your-Own-Writes)
        ↓
Connection Pooling (HikariCP / PgBouncer)
        ↓
Table Partitioning (Range / List / Hash on 1 Node)
        ↓
Horizontal Sharding (Shard Key Selection & Scatter-Gather)
        ↓
Hot Shard Problem & Consistent Hashing
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Technique | Solves Which Bottleneck? | What Does It NOT Solve? |
|-----------|-------------------------|-------------------------|
| **Read Replicas** | Read-heavy CPU load (`SELECT`s) | Write throughput (every write still hits the 1 Primary + replays on all Replicas!). |
| **Table Partitioning** | Huge table index bloat & fast archival (`DROP PARTITION`) | Single-server CPU/Disk IOPS ceiling. |
| **Sharding** | Write throughput & storage beyond 1 machine | Cross-shard `JOIN`s, global `UNIQUE` checks, and distributed ACID transactions become hard! |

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
| 1 | Contrast **Vertical Scaling** vs **Horizontal Scaling**. | Fundamentals | Hardware limits vs distributed complexity. |
| 2 | Difference between **Partitioning** and **Sharding**? | Architecture | Same node table split vs multi-node horizontal split. |
| 3 | Why do backends use **Connection Pools** (like HikariCP) instead of opening a new DB connection per API request? | Backend + DB | Avoiding TCP/TLS/process handshake overhead & max_connections exhaustion. |

### 2. Core (3 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 4 | Your app has 90% reads, 10% writes, and Primary CPU is at 95%. What is your simplest scaling step? | Read Replicas | Offload `SELECT`s to asynchronous Read Replicas. |
| 5 | After posting a comment, a user refreshes and doesn't see their own comment for 1 second! Diagnose and fix. | Replication Lag | Read-after-write routed to lagging Replica $\rightarrow$ read-your-own-writes from Primary/cache. |
| 6 | You have a `logs` table growing by 50M rows/month and need to delete logs older than 90 days without locking the DB. How? | Range Partitioning | Partition by month, then instant `DROP TABLE logs_2026_01` (metadata op, zero `DELETE` lock!). |

### 3. Advanced (2 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 7 | Why does **Consistent Hashing** beat naive `hash(key) % N` when adding a new shard? | Resharding | Modulo `N -> N+1` moves ~90% of keys; Consistent Hashing only moves ~$1/N$ keys! |
| 8 | What happens to `JOIN`s and `AUTO_INCREMENT` IDs once you shard a database across 8 servers? | Sharding Pain | Cross-shard joins become slow app-level scatter-gather; IDs need Snowflake/UUIDv7 instead of single-DB auto-increment. |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | You sharded `tweets` by `user_id`. Everything runs fast—except when Justin Bieber (100M followers) or a mega-celebrity posts, Shard 3 spikes to 100% CPU while Shards 1, 2, 4 sit at 5%! What is this called, and how do you mitigate it? | Hard | **Hot Key / Celebrity Partition** problem (salt key / split read cache in Redis). |
| 10 | Your team added 4 Read Replicas, yet `INSERT`/`UPDATE` latency got slightly *worse* and Primary CPU didn't drop for checkout APIs. Why? | Medium | Read Replicas only offload reads; writes still go to the single Primary (and Primary also streams WAL to 4 replicas!). |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** Shard key skew ("Hot Partition"). Keep celebrity reads cached in Redis or append a sub-shard salt for write-heavy hot keys.
- **Scenario 10:** Write-bound primaries cannot be scaled by Read Replicas; you need query/index optimization, batching, or write Sharding.
</details>

---

## 🏆 Mastery Criteria

- [ ] Walk through the 6-step DB Scaling Ladder before jumping to Sharding.
- [ ] Explain Replication Lag & Read-Your-Own-Writes cleanly.
- [ ] Pick a good Shard Key and identify Hot Shard / Scatter-Gather pitfalls.

---

## ➡️ Next Step

Review **[Interview Execution](../interview-execution/README.md)** to train how to answer live SQL, schema design, and DB debugging questions under SDE-1 interview pressure!

