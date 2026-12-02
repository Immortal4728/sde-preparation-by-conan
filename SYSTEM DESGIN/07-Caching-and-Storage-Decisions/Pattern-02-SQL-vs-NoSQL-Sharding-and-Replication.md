# Pattern 2: SQL vs. NoSQL, Sharding & Replication

> Know **Polyglot Persistence**—every serious system pairs **Relational SQL** with specialized stores (**Redis, Cassandra, S3, Elasticsearch**) based on data shape and **CAP Theorem**.

---

## Core Technical Intuition — Choosing the Right Storage Engine

| Need / Data Shape | Pick This Store | Why? |
|-------------------|-----------------|------|
| **Financial ledgers, Users, Orders, Strict ACID** | **PostgreSQL / MySQL** | Transactions, Foreign Keys, strong consistency (**CP** on primary) |
| **Sub-ms cache, Sessions, Rate Limit, Leaderboards** | **Redis** | In-memory KV + Sorted Sets (`ZSET`) |
| **Massive write logs, Chat history, IoT telemetry** | **Cassandra / DynamoDB** | Wide-column / LSM-tree fast writes, horizontal ring sharding (**AP**) |
| **Variable product attributes, CMS documents** | **MongoDB** | Flexible JSON documents without rigid schema migrations |
| **Full-text / Autocomplete / Fuzzy Search** | **Elasticsearch** | Inverted index (SQL `LIKE '%abc%'` fails at scale!) |
| **Images, Videos, PDFs, Backups** | **Object / Blob Storage (AWS S3)** | Cheap, infinitely durable, served via **CDN** (never put blobs in SQL!) |
| **Social Network 3-hop friends / Fraud rings** | **Graph DB (Neo4j)** | Fast multi-hop traversal without recursive SQL join explosion |

### CAP, Replication & Sharding (HLD Summary)
- **CAP:** During a Network Partition (`P`), choose **CP** (Money/Bookings: reject stale reads/writes) or **AP** (Social Feeds/Likes: serve slightly stale data via Eventual Consistency).
- **Replication:** **Primary-Replica (Master-Slave)** scales **Reads** (watch out for replication lag $\rightarrow$ route user's own writes to Primary briefly!). **Multi-Master** supports multi-region writes (hard conflict resolution!).
- **Sharding:** Splits **Writes & Storage** horizontally across DB nodes via a **Shard Key** (`user_id` or `hash`). Choose high-cardinality Shard Keys matching your primary query path to avoid **Cross-Shard Scatter-Gather** and **Hot Celebrity Shards**!

---

## 🎯 Question Progression

1. **Core:** You are designing **Instagram**. Where do User Auth, Photos/Videos, Followers/Feed Cache, and Search live? *(Postgres, S3 + CDN, Redis/Cassandra, Elasticsearch!)*
2. **Core:** Contrast **Master-Slave Replication** vs **Horizontal Sharding** (which bottleneck does each solve?).

---

## 🏆 Mastery Criteria

- [ ] Map every subsystem in an HLD diagram to the right DB/Storage type without guessing.
- [ ] Explain CAP (CP vs AP), Replication Lag, and Shard Key selection cleanly.

---

## ➡️ Next Step

Move to **[Section 08: Async Messaging & Resiliency](../08-Async-Messaging-and-Resiliency/README.md)**!

