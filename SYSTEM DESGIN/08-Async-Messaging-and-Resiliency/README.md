# 📨 Async Messaging & Resiliency — Patterns & Fundamentals

> Keep user-facing APIs fast and keep failures isolated—decouple slow background work with **Kafka / SQS** and stop cascading outages with **Rate Limiters, Circuit Breakers & Idempotency**.

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: Message Queues, Kafka & Event-Driven Architecture](./Pattern-01-Message-Queues-Kafka-and-Event-Driven.md) | Load Leveling, Point-to-Point (SQS/RabbitMQ) vs Pub-Sub (Kafka), DLQ, Outbox Pattern | *"How do I absorb 100k/sec write spikes and run slow tasks asynchronously without dropping events?"* |
| [Pattern 02: Rate Limiting, Circuit Breakers & Idempotency](./Pattern-02-Rate-Limiting-Circuit-Breakers-and-Idempotency.md) | Token Bucket vs Sliding Window, Circuit Breaker states, Idempotency Keys for Payments | *"How do I stop abuse, survive slow downstream services, and never double-charge a credit card?"* |

