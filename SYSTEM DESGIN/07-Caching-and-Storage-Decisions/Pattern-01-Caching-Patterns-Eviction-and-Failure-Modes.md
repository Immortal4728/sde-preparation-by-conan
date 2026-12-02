# Pattern 1: Caching Patterns, Eviction & Failure Modes

> Cache is the fastest way to scale read-heavy systems—**unless** cache staleness or a **Thundering Herd** takes down your database!

---

## Core Technical Intuition

### 1. The 3 Caching Strategies
1. **Cache-Aside (Lazy Loading):** App checks Redis $\rightarrow$ miss $\rightarrow$ reads DB $\rightarrow$ writes Redis. On DB write, **invalidate (delete)** the cache key (`DEL user:42`) rather than overwriting it to avoid concurrent stale races!
2. **Write-Through:** App writes to Cache, Cache **synchronously** writes to DB. Always fresh, higher write latency.
3. **Write-Back (Write-Behind):** App writes to Cache (fast ACK!), Cache flushes asynchronously to DB later. **Fastest writes, risk of data loss if cache node dies before flush!**

### 2. Eviction Policies & Redis vs. Memcached
- **LRU** (evict oldest unused), **LFU** (evict least frequently used), **TTL** (auto-expire after $X$ seconds).
- **Redis** > Memcached in most modern backends because Redis offers **Sorted Sets (`ZSET` for Leaderboards/Rate Limiting), Lists, Hashes, Pub/Sub, and Persistence (RDB/AOF)**!

### 3. The 3 Cache Failure Modes (Interview Gold!)
| Failure Mode | What Happens | Exact Fix |
|--------------|-------------|-----------|
| **Cache Stampede (Thundering Herd)** | Hot key expires $\rightarrow$ 10,000 requests miss simultaneously and crush DB | **Single-flight / Mutex Lock** on cache rebuild + **Jittered TTL** (randomize TTL slightly so keys don't expire together!) |
| **Cache Penetration** | Attacker queries non-existent IDs (`id=-1`) $\rightarrow$ always misses cache & hits DB | Cache `NULL` placeholder with short TTL, or put a **Bloom Filter** in front! |
| **Cache Avalanche** | Whole Redis cluster restarts or 1M keys share exact midnight TTL $\rightarrow$ all traffic hits DB | Cluster HA (Redis Sentinel/Cluster) + Jittered TTLs! |

---

## 🎯 Question Progression

1. **Must Master:** Compare **Cache-Aside**, **Write-Through**, and **Write-Back** (and explain why invalidating on write beats updating in Cache-Aside).
2. **Core:** How do **Bloom Filters** and **TTL Jitter** protect against Cache Penetration and Stampedes?

---

## 🏆 Mastery Criteria

- [ ] Pick the right caching strategy for read-heavy vs write-heavy workloads.
- [ ] Explain Stampede, Penetration, and Avalanche with exact mitigations.

---

## ➡️ Next Step

Move to **[Pattern 02: SQL vs NoSQL, Sharding & Replication](./Pattern-02-SQL-vs-NoSQL-Sharding-and-Replication.md)**!

