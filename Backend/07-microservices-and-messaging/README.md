# 🚀 Module 07: Microservices & Event-Driven Architecture (Advanced)

> Move beyond single monoliths—master **Sync (`RestClient`/`Feign`) vs Async (`Kafka`)** communication, **API Gateways**, **Resilience4j Circuit Breakers**, **Dead-Letter Topics**, and **Distributed Transactions (Outbox & Saga)**.

---

## 🗺️ Module Structure

| Document | Focus | Key Question |
|---|---|---|
| [01 — Inter-Service Calls, Gateway & Tracing](./01-interservice-communication-and-gateway.md) | `RestClient`/`WebClient`/OpenFeign, API Gateway, Service Discovery, Correlation IDs | *"How do you trace a single user request across 5 independent Spring Boot microservices?"* |
| [02 — Spring Kafka, Resilience4j & Outbox](./02-kafka-event-driven-resilience-and-outbox.md) | Kafka Topics/Partitions/Groups, DLT, Resilience4j Circuit Breaker/Retry, Outbox & Saga | *"How do you avoid losing an event when saving to Postgres and publishing to Kafka?"* |

