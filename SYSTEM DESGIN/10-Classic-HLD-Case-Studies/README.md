# 🏛️ Classic HLD Case Studies — Patterns & Blueprints

> Don't memorize 25 system diagrams. Every HLD interview reduces to **3 Architecture Archetypes**: Read-Heavy Redirects/Caches, Real-Time Fan-Out/Messaging, and High-Consistency Transactions.

---

## 🎯 Pattern Roadmap (Top 25 Systems Mapped!)

| Pattern Archetype | Core Systems Covered | Key Bottleneck & Signature Pattern |
|-------------------|---------------------|------------------------------------|
| [Pattern 01: Read-Heavy & Link Systems](./Pattern-01-Read-Heavy-and-Link-Systems.md) | **URL Shortener (TinyURL)**, **Pastebin**, **Distributed Cache**, **Typeahead / Autocomplete** | Base62 + Counter/Snowflake, Redis Cache-Aside, Consistent Hashing, Trie/Prefix Cache |
| [Pattern 02: Real-Time Feeds & Messaging](./Pattern-02-Real-Time-Feeds-and-Messaging.md) | **WhatsApp / Chat**, **Twitter / News Feed**, **Notification System**, **Instagram**, YouTube/Netflix | WebSockets + Presence, Hybrid Fan-Out (Write vs Read), Kafka + DLQ, S3 + CDN + HLS |
| [Pattern 03: High-Consistency & Geo Systems](./Pattern-03-High-Consistency-and-Booking-Systems.md) | **Payment System (Razorpay)**, **Ticketmaster / BookMyShow**, **Uber / Ride-Sharing**, **Rate Limiter**, Zomato/Amazon | Idempotency Keys + ACID, Seat Lock TTL + `FOR UPDATE`, GeoHash / QuadTree, Redis Lua |

