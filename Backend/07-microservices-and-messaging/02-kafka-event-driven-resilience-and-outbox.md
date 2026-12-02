# 02 — Spring Kafka, Resilience4j & Outbox / Saga

---

## 1. Spring Kafka Essentials (`@KafkaListener` & `KafkaTemplate`)

- **Partition Key Ordering:** Pass `userId` / `orderId` as the Kafka message key so all events for one user land in the **same Partition** (guaranteeing strict per-user order!).
- **Consumer Groups & Rebalancing:** Consumers in the same `group-id` split partitions among themselves; different `group-id`s (Email vs Analytics) each receive independent copies of every message!
- **Consumer Idempotency + DLT (Dead-Letter Topic):** Kafka guarantees **at-least-once** delivery—consumers MUST be **idempotent** (track processed `event_id` in DB/Redis!) and route permanently failing messages to a `.DLT` topic after bounded retries!

---

## 2. Resilience4j (Circuit Breaker, Retry, TimeLimiter)

- **`@CircuitBreaker`:** Stops calling a failing downstream service (`Closed` $\rightarrow$ `Open` $\rightarrow$ `Half-Open`), returning a graceful fallback instead of exhausting threads.
- **`@Retry`:** Only retry **idempotent** calls (`GET`, or `POST` with `Idempotency-Key`) with **exponential backoff + jitter**!

---

## 3. Distributed Transactions: Outbox & Saga (No 2PC!)

- **Transactional Outbox:** Inside ONE local DB transaction, insert the `Order` row AND an `outbox_event` row. A background poller/Debezium reliably publishes `outbox_event` to Kafka—zero dual-write inconsistency!
- **Saga Pattern (Choreography via Events or Orchestration):** Break a cross-service flow (`Reserve Inventory -> Charge Card -> Confirm Order`) into local ACID steps + **Compensating Transactions** (`Release Inventory`) if a downstream step fails!

---

## 🏆 Mastery Criteria

- [ ] Explain Kafka partitioning by key, consumer groups, at-least-once idempotency, and DLTs.
- [ ] Explain why you only `@Retry` idempotent operations and how Transactional Outbox solves dual-write bugs.

---

**Next:** [Module 08 — Git, Docker & Linux Essentials](../08-docker-git-and-deployment/README.md)

