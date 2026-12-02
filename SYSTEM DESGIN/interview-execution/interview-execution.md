# 🎯 SDE-1 System Design (LLD & HLD) Live Playbook

---

## 1. Live 45-Minute LLD / Machine Coding Loop

1. **Clarify Scope (5 min):** Confirm 4–5 core requirements & concurrency expectations (*"Should two entry gates be able to book concurrently?"*).
2. **List Nouns $\rightarrow$ Core Entities & Enums (5 min):** Keep classes clean and cohesive (SRP).
3. **Pick 2–3 Patterns Explicitly (5 min):** Tell the interviewer *why* (*"I'll extract a `PricingStrategy` interface so new weekend/surge rates obey Open/Closed"*).
4. **Implement Clean Bottom-Up Code (25 min):** Enums/Models $\rightarrow$ Interfaces & Implementations $\rightarrow$ Thread-Safe Service/Manager $\rightarrow$ `Main` Demo!
5. **Walk Through Edge Cases (5 min):** Null/invalid state transitions, out-of-stock/full capacity, concurrent double-booking.

---

## 2. Live 45-Minute HLD Loop

1. **Clarify Requirements (5 min):** 3–4 Functional features + Non-Functional (Consistency vs Availability, Latency target, Read/Write ratio).
2. **Back-of-the-Envelope Math (3 min):** Users $\rightarrow$ RPS ($\text{DAU}/10^5$) $\rightarrow$ Storage.
3. **Draw High-Level Diagram First (10 min):** `Client -> CDN/LB -> API Gateway -> Services -> Cache/DB/Queue`. Keep it clean!
4. **Deep Dive 2 Core Bottlenecks (15 min):** APIs, DB Schema (SQL vs NoSQL choice!), plus the specific hard problem (e.g., Base62 Counter for TinyURL, Seat Lock TTL for BookMyShow, Hybrid Fan-out for Twitter).
5. **Handle Failures & Scale (7 min):** Cache Stampede, DLQs, Circuit Breakers, Idempotency Keys, Replication Lag.

---

## 3. Top 15 Rapid-Fire System Design Questions (SDE-1)

1. Contrast **Composition vs Inheritance** and **Aggregation vs Composition**.
2. Explain all 5 **SOLID** principles with real code examples.
3. Write a **Thread-Safe Singleton** and explain why **`volatile`** is needed.
4. Contrast **Strategy vs State** and **Decorator vs Proxy vs Adapter**.
5. Design **Parking Lot** / **LRU Cache ($O(1)$)** / **Vending Machine** / **Splitwise**.
6. Contrast **L4 vs L7 Load Balancer** and explain why app servers must be **stateless**.
7. How does **Consistent Hashing + Virtual Nodes** improve on `hash(key) % N`?
8. Contrast **Cache-Aside**, **Write-Through**, and **Write-Back**, plus **Cache Stampede** prevention.
9. When do you choose **PostgreSQL vs Redis vs Cassandra vs S3 vs Elasticsearch**?
10. Contrast **Kafka** vs **RabbitMQ/SQS** and explain **Dead-Letter Queues (DLQ)**.
11. Contrast **Token Bucket** vs **Fixed/Sliding Window** Rate Limiting.
12. Explain **Circuit Breaker** states and **Idempotency Keys**.
13. Design **URL Shortener (TinyURL)** end-to-end (`301` vs `302`, Base62, Counter vs Hash).
14. Design **WhatsApp** or **Twitter Feed** (WebSockets + Hybrid Fan-Out).
15. Design **BookMyShow** or **Payment System** (Seat Lock TTL vs ACID + Idempotency).

