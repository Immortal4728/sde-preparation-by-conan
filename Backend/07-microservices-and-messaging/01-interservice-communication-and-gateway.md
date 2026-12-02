# 01 — Inter-Service Calls, API Gateway & Distributed Tracing

---

## 1. Synchronous Service-to-Service Clients in Spring

- **`RestClient` (Spring 6.1+):** Clean, modern synchronous fluent HTTP client replacing legacy `RestTemplate`.
- **`WebClient`:** Non-blocking reactive HTTP client (ideal when fanning out 5 parallel downstream calls via `Mono.zip()`).
- **OpenFeign:** Declarative `@FeignClient` interface where Spring generates HTTP implementation automatically.
- **Golden Rule:** **ALWAYS configure strict Connect + Read Timeouts** on every HTTP client! Zero timeout = hung Tomcat threads = total outage!

---

## 2. API Gateway, Service Discovery & Tracing

- **API Gateway (Spring Cloud Gateway):** Handles external routing, **JWT auth verification**, **rate limiting**, and TLS termination once at the edge so internal services don't duplicate auth boilerplate.
- **Service Discovery:** Maps logical names (`http://order-service/orders`) to live pod IPs via Kubernetes DNS or Eureka/Consul.
- **Distributed Tracing (Micrometer + OpenTelemetry / Zipkin):** Injects `traceparent` / `X-Correlation-Id` across HTTP & Kafka headers so every log line across 5 microservices links to the same trace!

---

## 🏆 Mastery Criteria

- [ ] Contrast `RestClient`, `WebClient`, and OpenFeign and explain why strict timeouts are mandatory.
- [ ] Explain API Gateway responsibilities and how `trace_id` links logs across microservices.

---

**Next:** [02 — Spring Kafka, Resilience4j & Outbox Pattern](./02-kafka-event-driven-resilience-and-outbox.md)

