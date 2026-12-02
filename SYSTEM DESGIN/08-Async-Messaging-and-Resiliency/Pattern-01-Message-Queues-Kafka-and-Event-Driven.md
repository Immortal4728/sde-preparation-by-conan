# Pattern 1: Message Queues, Kafka & Event-Driven Architecture

> Never make a user wait 3 seconds for emails, analytics, or video encoding during an HTTP `POST`. Push an event to a queue and return `202 Accepted` in 20ms!

---

## Core Technical Intuition — Queue vs. Distributed Event Log (Kafka)

```text
1. POINT-TO-POINT QUEUE (RabbitMQ / AWS SQS):
   Producer ──► [ Q: msg1, msg2, msg3 ] ──► Worker Pool (Each message consumed ONCE & deleted!)

2. PUB-SUB DISTRIBUTED LOG (Apache Kafka):
   Producer ──► [ Topic: "order_placed" (Partitions 0, 1, 2) ]  (Persisted on disk + Replayable!)
                    ├──► Consumer Group A (Email Service)     <-- Reads every message!
                    └──► Consumer Group B (Analytics Service) <-- Also reads every message!
```

### Key Production Patterns
- **Load Leveling (Traffic Spikes):** During a flash sale, 100,000 orders/sec hit the queue while DB workers safely process at 5,000/sec without crashing the database!
- **Dead-Letter Queue (DLQ):** If a poisoned message crashes a consumer 3 times, move it to a DLQ for inspection instead of blocking the entire queue!
- **Transactional Outbox Pattern:** Never commit a DB row and publish to Kafka separately without protection (DB could commit and Kafka call could fail!). Write the event into an `outbox` table inside the **same DB transaction**, then let a relay publish it to Kafka!

---

## 🎯 Question Progression

1. **Core:** Contrast **RabbitMQ / SQS (Queue)** vs **Apache Kafka (Log)** — when do you choose Kafka? *(High throughput, multiple independent consumer groups, ordered partition replay!).*
2. **Core:** How do you guarantee strict **message ordering** in Kafka across 10 consumers for a single user's bank transactions? *(Partition by `user_id`! Kafka guarantees order **within a single partition**, not across partitions!).*

---

## 🏆 Mastery Criteria

- [ ] Explain Async Decoupling, Load Leveling, and DLQs clearly.
- [ ] Explain Kafka Topics, Partitions, Consumer Groups, and Outbox Pattern.

---

## ➡️ Next Step

Move to **[Pattern 02: Rate Limiting, Circuit Breakers & Idempotency](./Pattern-02-Rate-Limiting-Circuit-Breakers-and-Idempotency.md)**!

