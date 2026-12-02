# Pattern 2: Consistent Hashing & API Gateway

> Understand why `hash(key) % N` breaks distributed caches/databases during scaling, how **Consistent Hashing + Virtual Nodes** solves it, and how **API Gateways** unify microservices.

---

## 🔍 Beginner Audit: Why `hash(key) % N` Fails When 1 Node Crashes

Suppose you partition 10M Redis keys across $N = 4$ servers using `server = hash(key) % 4`:
- Server 3 crashes $\rightarrow$ now $N = 3$ (`hash(key) % 3`)!
- Almost **75%–90% of all keys** suddenly hash to different servers $\rightarrow$ catastrophic **Cache Miss Storm** crashes your database!

---

## Core Technical Intuition — The Hash Ring & Virtual Nodes

Core mental model:

> **"Place both Servers and Keys onto a $0 \dots 2^{32}-1$ circular ring. Walk clockwise from a Key to find its Server. Adding/removing 1 server only shifts $\approx 1/N$ keys!"**

```text
                  0 (S0)
              . '   ' .
       Key K1           Key K2
          .               .
     (S3) .               . (S1) ◄── Key K2 lands here!
          .               .
            ' .       . '
                (S2)
```
- **Why Virtual Nodes (VNodes)?** With only 3–4 physical servers on a ring, random hashing can leave one server owning 60% of the ring! Giving each physical server **100–200 Virtual Nodes** (`S1#1`, `S1#2`...) evenly balances load—and when `S1` dies, its keys spread evenly across *all* surviving servers instead of overloading just `S2`! *(Used in **DynamoDB, Cassandra, Memcached**).*

### API Gateway & Communication Protocols
- **API Gateway:** Single entry point for clients handling **Auth (JWT validation), Rate Limiting, SSL Termination, Request Routing, and Response Aggregation** (so internal microservices stay protected inside a private network).
- **REST vs GraphQL vs gRPC vs WebSockets:**
  - **REST:** Public APIs, HTTP caching, simple CRUD.
  - **GraphQL:** Mobile/Web clients needing custom nested fields without over-fetching.
  - **gRPC:** Internal **service-to-service** calls (HTTP/2 + binary Protobuf = 5–10× faster than JSON).
  - **WebSockets:** Persistent bidirectional push (**Chat, Live Sports/Stock Tickers**).

---

## 🎯 Question Progression

1. **Must Master:** Trace what happens when a node leaves a `hash(key) % N` cluster vs a **Consistent Hashing Ring**.
2. **Core:** What problem do **Virtual Nodes** solve on a Consistent Hashing ring?
3. **Core:** Why do companies expose **REST/GraphQL** at the **API Gateway** externally, yet use **gRPC** internally between microservices?

---

## 🏆 Mastery Criteria

- [ ] Explain Consistent Hashing and Virtual Nodes clearly on a whiteboard.
- [ ] Explain API Gateway responsibilities and REST vs GraphQL vs gRPC vs WebSockets.

---

## ➡️ Next Step

Move to **[Section 07: Caching & Storage Decisions](../07-Caching-and-Storage-Decisions/README.md)**!

