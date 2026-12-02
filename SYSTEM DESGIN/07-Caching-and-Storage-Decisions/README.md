# 💾 Caching & Storage Decisions — Patterns & Fundamentals

> Choose the right storage engine (**Postgres vs Redis vs MongoDB vs Cassandra vs S3**) and protect databases from overload using **Caching & Sharding**.

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: Caching Patterns, Eviction & Failure Modes](./Pattern-01-Caching-Patterns-Eviction-and-Failure-Modes.md) | Cache-Aside, Write-Through, Write-Back, Redis vs Memcached, LRU/LFU/TTL, Stampede & Penetration | *"How do I keep cache and DB in sync, and stop 10,000 concurrent misses from crashing my DB?"* |
| [Pattern 02: SQL vs NoSQL, Sharding & Replication](./Pattern-02-SQL-vs-NoSQL-Sharding-and-Replication.md) | Polyglot Persistence (Blob S3, Time-series, Graph, KV, Document), CAP, Replicas, Sharding | *"Which database fits this workload, and how do I shard writes when 1 DB maxes out?"* |

