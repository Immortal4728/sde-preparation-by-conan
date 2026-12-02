# Pattern 2: Rate Limiting, Circuit Breakers & Idempotency

> The 3 resilience shields every production backend needs so bots, slow dependencies, and flaky mobile networks don't corrupt data or take down your servers.

---

## Core Technical Intuition

### 1. Distributed Rate Limiting (API Gateway + Redis)
- **Token Bucket** *(Best general purpose)*: Refills tokens at steady rate; allows short controlled bursts up to bucket capacity.
- **Sliding Window Counter / Log** *(Best strict limit)*: Prevents boundary burst spikes (`100` reqs at `00:59` + `100` reqs at `01:01` in Fixed Window!).
- **Why Redis + Lua?** Reading count + incrementing in 2 separate network calls causes a race condition; a **Redis Lua script** executes atomically on 1 thread! Returns HTTP **`429 Too Many Requests`**.

### 2. Circuit Breaker Pattern (Stop Cascading Failures!)
```text
[ CLOSED ] ──(Failure rate > 50%)──► [ OPEN ] (Fail fast! Don't call broken Service B!)
    ▲                                    │
    │ (Probes succeed!)           (Wait cooldown e.g. 30s)
    └────── [ HALF-OPEN ] ◄──────────────┘
```
- **Why needed?** If Payment Gateway takes 30s to time out, all Tomcat worker threads block waiting on it—taking down your *entire* website (including Login and Browsing!). Circuit Breaker fails fast in < 1ms!

### 3. Idempotency Keys (Preventing Double Charges!)
- User clicks "Pay \$50", mobile network drops the response, user taps "Pay" again!
- **Fix:** Client generates a unique `Idempotency-Key: uuid-123` header. Server stores `(idempotency_key, cached_response)` in Redis/DB inside the transaction. Retrying with `uuid-123` returns the original result **without charging twice!**

---

## 🎯 Question Progression

1. **Must Master:** Why does **Fixed Window** rate limiting fail at minute boundaries, and how do **Token Bucket** or **Sliding Window** fix it?
2. **Core:** Walk through the 3 states of a **Circuit Breaker** (`Closed`, `Open`, `Half-Open`).
3. **Core:** Explain how an **Idempotency Key** makes `POST /payments` safe to retry.

---

## 🏆 Mastery Criteria

- [ ] Compare Token Bucket, Fixed Window, and Sliding Window rate limiting.
- [ ] Explain Circuit Breaker and Idempotency Keys cleanly.

---

## ➡️ Next Step

Move to **[Section 09: Distributed Primitives & Observability](../09-Distributed-Primitives-and-Observability/README.md)**!

