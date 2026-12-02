# ⚡ How to Spot Bottlenecks & Select LLD / HLD Patterns

> Just like in DSA (`Brute Force -> Bottleneck -> Pattern`), System Design fails when you jump straight to buzzwords ("Use Kafka and Sharding!"). Always start simple, spot the exact bottleneck, and pick the matching pattern.

---

## Part 1: LLD Signal-to-Pattern Selector

| Signal in Requirements | Bottleneck in Naive Code | Reach Immediately For |
|------------------------|--------------------------|-----------------------|
| *"Supports multiple pricing/split/eviction/matching rules that will grow"* | Giant `if-else` / `switch` violating OCP | **Strategy Pattern** (+ **Factory**) |
| *"Entity moves through strict lifecycle steps with invalid action rules"* | Scattered `status` enum checks across methods | **State Pattern** |
| *"Multiple screens/users/services react whenever X changes"* | Hardcoded calls inside core service | **Observer Pattern** |
| *"Dynamically stack optional add-ons or wrap auth/caching"* | Subclass explosion (`CoffeeWithMilkAndSoy...`) | **Decorator** (features) / **Proxy** (access/cache) |
| *"Sequential chain of handlers/approvers/loggers or ATM notes"* | Monolithic processing loop | **Chain of Responsibility** |
| *"Support Undo / Redo or queued task execution"* | Irreversible direct method calls | **Command Pattern** |
| *"Object has 6+ optional configs and must be immutable"* | Unreadable telescoping constructor | **Builder Pattern** |
| *"2 threads/gates try to book the same spot/seat simultaneously"* | Check-then-act Race Condition | **`AtomicBoolean` / `synchronized(resource)` / Seat Lock TTL** |

---

## Part 2: HLD Bottleneck-to-Component Selector

| Signal / Scale Bottleneck | Why Naive Single-Box Architecture Breaks | Reach Immediately For |
|---------------------------|-----------------------------------------|-----------------------|
| **Single app server hits CPU/RPS cap** | Cannot handle > ~10k RPS; local sessions break across servers | **Stateless App Servers + L7 Load Balancer** |
| **Read latency slow / DB CPU at 95% on 100:1 reads** | Hitting disk B+Trees for identical repeated lookups | **Redis Cache-Aside** + **Read Replicas** + **CDN** (static/media) |
| **Hot cache key expires & 10k reqs hit DB together** | Cache Stampede / Thundering Herd | **Single-flight Lock + Jittered TTL** (+ Bloom Filter for penetration) |
| **Static images/videos choking app bandwidth** | Serving MBs through application servers | **AWS S3 (Blob) + Pull CDN** |
| **Slow email/PDF/analytics makes API wait 3s, or flash-sale spikes crash DB** | Synchronous blocking & unbuffered write bursts | **Kafka / SQS Async Queue** (+ **DLQ** + Outbox) |
| **1 DB node hits storage or write IOPS limit** | Single Primary write ceiling | **Horizontal Sharding** (`user_id` shard key + Consistent Hashing) |
| **Prevent double-charge on mobile payment retries** | Non-idempotent `POST /pay` executes twice | **Idempotency Key** + PostgreSQL ACID Double-Entry Ledger |
| **2D proximity search ("Drivers within 3km")** | Standard SQL 1D B+Tree index fails 2D radius scans | **GeoHash / QuadTree / Redis `GEO`** |
| **Real-time chat or live scoreboard pushes** | HTTP polling wastes bandwidth & adds lag | **WebSockets** + Redis Presence |

