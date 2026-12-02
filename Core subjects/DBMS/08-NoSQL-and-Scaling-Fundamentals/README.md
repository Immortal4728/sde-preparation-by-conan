# 🌐 NoSQL & Scaling Fundamentals — Patterns & Fundamentals

> When a single PostgreSQL/MySQL node hits CPU, disk, or write limits—or when data doesn't fit rigid tables—you need to know **SQL vs NoSQL**, **CAP Theorem**, **Replication**, **Partitioning**, and **Sharding**.

---

## 📖 Essential Vocabulary (Read First!)

| Term | Meaning |
|------|---------|
| **Vertical Scaling (Scale Up)** | Buy a bigger server (more CPU/RAM/NVMe) — simple, hits hardware ceiling |
| **Horizontal Scaling (Scale Out)** | Add more servers — requires **Replication** (reads) or **Sharding** (writes/storage) |
| **CAP Theorem** | During a Network **P**artition, a distributed store must choose **C**onsistency or **A**vailability |
| **Read Replica** | Asynchronous copy of Primary DB that absorbs read traffic (`SELECT`s) |
| **Partitioning** | Splitting one huge table into smaller physical chunks **on the same DB server** (e.g., by month) |
| **Sharding** | Splitting data horizontally across **multiple independent DB servers** by a Shard Key |
| **Connection Pooling** | Reusing open DB connections (e.g., HikariCP) instead of paying TCP + Auth overhead per query |

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: SQL vs NoSQL & CAP Trade-offs](./Pattern-01-SQL-vs-NoSQL-and-CAP-Tradeoffs.md) | Relational vs Document/KV/Wide-Column/Graph, CAP & Eventual Consistency | *"Should this system use PostgreSQL, Redis, MongoDB, or Cassandra—and why?"* |
| [Pattern 02: Sharding, Replication & Partitioning](./Pattern-02-Sharding-Replication-and-Partitioning.md) | Read Replicas, Replication Lag, Partitioning vs Sharding, Connection Pools | *"How do I scale reads, scale writes, and keep connection pools from crashing?"* |

