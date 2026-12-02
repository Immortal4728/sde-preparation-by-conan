# Pattern 1: SQL vs. NoSQL & CAP Trade-offs

> Never pick NoSQL just because "it scales" or SQL just out of habit. Pick based on **data relationships, consistency requirements, and query access patterns**.

---

## 🔍 Beginner Audit: "MongoDB Is Always Faster Than SQL!" (Myth vs. Reality)

- ❌ **Myth:** SQL can't scale and NoSQL replaces SQL.
- ✅ **Reality:**
  - Modern SQL (PostgreSQL/MySQL) with proper indexes easily handles **tens of thousands of queries/sec** and terabytes of data.
  - NoSQL shines when you have **massive write throughput**, **unstructured/evolving schemas**, **key-value caching**, or **geo-distributed scale**—at the cost of giving up complex `JOIN`s and multi-row ACID guarantees!

---

## Core Technical Intuition — The 4 NoSQL Families & CAP Theorem

Core mental model:

> **"Model around ACID & relationships? Use SQL. Model around pure access patterns, extreme write scale, or ephemeral speed? Pick the matching NoSQL family."**

| Database Family | Examples | Best Use Case | Trade-Off |
|-----------------|----------|---------------|-----------|
| **Relational (SQL)** | PostgreSQL, MySQL | Banking, Orders, Users, complex `JOIN`s, strict ACID | Harder to horizontally shard writes |
| **Key-Value** | Redis, DynamoDB | Caching, sessions, rate limiters, leaderboards | Simple lookups by key only |
| **Document** | MongoDB, Firestore | Product catalogs with varying attributes, CMS, JSON logs | Weak cross-document joins |
| **Wide-Column** | Cassandra, HBase | IoT time-series, write-heavy chat/telemetry logs | Must design tables strictly per query; no ad-hoc joins |
| **Graph** | Neo4j | Fraud rings, social network shortest-path (3+ hops) | Harder to partition at massive scale |

### CAP Theorem (During a Network Partition)
```text
Network Split Occurs (Node A cannot talk to Node B):
   ├── Choose CP (Consistency + Partition Tolerance): Reject writes/reads on minority side
   │   so clients NEVER see stale data. (e.g., Banking, Zookeeper, HBase)
   └── Choose AP (Availability + Partition Tolerance): Every node keeps answering,
       even if stale, and syncs later (Eventual Consistency). (e.g., Cassandra, DynamoDB, Social Feeds)
```

---

## 🛠️ Decision Comparison Template (SQL vs Document vs KV)

```text
1. E-commerce Checkout / Payments / Inventory  ──► PostgreSQL (ACID + Foreign Keys)
2. Product Catalog (Laptop has RAM; Shirt has Size) ──► MongoDB / Postgres JSONB
3. API Rate Limiter / Session Store / Hot Cache ──► Redis (In-memory sub-ms KV)
4. 1M GPS Pings / Second (Uber Driver Locations) ──► Cassandra / Redis Geo
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Evaluating **Eventual Consistency** in an AP system (Read Replica / NoSQL):

| Time | Action | Client Sees | Why? |
|------|--------|-------------|------|
| `t = 0ms` | User updates bio to `"SDE-1"` (hits Primary) | `"SDE-1"` | Primary committed |
| `t = 20ms` | User refreshes page (routed to Replica before sync!) | Old bio `"Student"` ⚠️ | Asynchronous replication lag (~50ms)! |
| `t = 60ms` | Sync completes; user refreshes again | `"SDE-1"` ✅ | Eventually consistent! |

---

## 💡 Conceptual Depth Progression

```text
SQL vs NoSQL Core Differences (Schema, Joins, ACID)
        ↓
4 NoSQL Data Models (KV, Document, Wide-Column, Graph)
        ↓
CAP Theorem (Why P is mandatory; CP vs AP)
        ↓
Eventual Consistency & Read-Your-Own-Writes
        ↓
Polyglot Persistence (Using Postgres + Redis together!)
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Scenario | Correct Choice | Why Not the Alternative? |
|----------|----------------|--------------------------|
| **Strict financial ledger / double-entry accounting** | **Relational SQL (PostgreSQL)** | Needs strict multi-row ACID + `CHECK` + FK constraints. |
| **Caching hot DB queries (`user:42` profile)** | **Redis (Key-Value)** | In-memory $O(1)$ lookup avoids hitting disk B+Trees repeatedly. |
| **Need flexible attributes inside an otherwise relational app** | **PostgreSQL `JSONB` column** | Gives relational ACID + flexible JSON without running two separate databases! |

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
| 1 | Compare **SQL vs NoSQL** across Schema, Scaling, Joins, and ACID. | Fundamentals | Crisp side-by-side comparison. |
| 2 | State the **CAP Theorem** and explain why a distributed system cannot guarantee C + A simultaneously during a Partition (P). | Distributed Systems | Network splits force either blocking (CP) or serving stale data (AP). |
| 3 | Match **Redis**, **MongoDB**, **PostgreSQL**, and **Cassandra** to 4 real backend features. | Tech Selection | Picking the right tool for the workload. |

### 2. Core (3 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 4 | When does **MongoDB** hurt you compared to PostgreSQL? | Anti-Patterns | Highly relational M:N data requiring frequent joins & multi-entity transactions. |
| 5 | What is **Eventual Consistency**, and give a real product feature where it's totally fine vs where it's fatal? | Trade-offs | YouTube view counts / likes (fine) vs bank balance / seat booking (fatal). |
| 6 | What is **Polyglot Persistence**? Give an example in an e-commerce backend. | Architecture | Postgres for Orders + Redis for Cart/Cache + Elasticsearch for Product Search. |

### 3. Advanced (2 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 7 | Explain **PACELC** theorem briefly (extending CAP when there is NO partition). | Distributed Theory | Even without partitions, systems trade **L**atency vs **C**onsistency! |
| 8 | Compare **MongoDB** vs **PostgreSQL `JSONB`** (with GIN index). When do you even need a separate Document DB? | Practical Backend | Postgres `JSONB` handles moderate semi-structured needs inside 1 ACID DB; MongoDB wins when horizontal sharding of documents is primary. |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | An interviewer asks: *"We are building a Twitter-like feed and a payment wallet. Can we put both in Cassandra?"* | Medium | Separate workloads: Cassandra/AP fits high-write timelines; Wallet **requires** CP/ACID SQL! |
| 10 | Why does Redis handle 100,000+ ops/sec on a single thread while PostgreSQL handles far fewer? | Easy-Medium | Redis stores data **in RAM** with zero disk seeks/locks on hot paths, whereas Postgres persists ACID WAL + B+Tree pages to disk. |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** Never use an AP / eventually consistent store for financial balances; pair Postgres (wallet/transactions) with NoSQL/cache (feeds).
- **Scenario 10:** RAM access (~100ns) vs disk/WAL fsync (~ms), plus no complex SQL parsing/join planner overhead.
</details>

---

## 🏆 Mastery Criteria

- [ ] Clearly justify SQL vs NoSQL choice without generic buzzwords.
- [ ] Explain CAP Theorem and Eventual Consistency with concrete examples.
- [ ] Match KV, Document, Wide-Column, and Graph stores to real backend problems.

---

## ➡️ Next Step

Move to **[Pattern 02: Sharding, Replication & Partitioning](./Pattern-02-Sharding-Replication-and-Partitioning.md)** to master how databases scale reads, writes, and connection pools!

