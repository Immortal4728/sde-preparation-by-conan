# Pattern 1: HTTP Versions, WebSockets & API Protocols

> Master HTTP semantics, why HTTP/2 and HTTP/3 solved Head-of-Line blocking, and how REST, GraphQL, gRPC, and WebSockets compare.

---

## Core Technical Intuition

### 1. HTTP Methods, Idempotency & Status Codes
| Method | Safe? | Idempotent? | Purpose |
|--------|:-----:|:-----------:|---------|
| **`GET`** | ✅ Yes | ✅ Yes | Fetch resource |
| **`POST`** | ❌ No | ❌ No | Create resource / trigger action (running twice creates 2 orders!) |
| **`PUT`** | ❌ No | ✅ Yes | Replace entire resource (running twice leaves the exact same final state) |
| **`PATCH`** | ❌ No | ❌/⚠️ | Partial update |
| **`DELETE`** | ❌ No | ✅ Yes | Delete resource |

- **Status Codes:** `2xx` Success (`200 OK`, `201 Created`, `204 No Content`) | `3xx` Redirect (`301 Permanent`, `302/307 Temp`, `304 Not Modified`) | `4xx` Client Error (`400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`, `429 Too Many Requests`) | `5xx` Server Error (`500 Internal`, `502 Bad Gateway`, `503 Unavailable`, `504 Gateway Timeout`).

### 2. HTTP/1.1 vs. HTTP/2 vs. HTTP/3
- **HTTP/1.1:** Text-based, 1 request at a time per TCP connection (Keep-Alive reuses TCP, **but** suffers **HTTP Head-of-Line [HoL] Blocking**—browsers open ~6 parallel TCP connections to work around it).
- **HTTP/2:** Binary framing + **Multiplexing** (multiple parallel streams over **1 TCP connection!**) + Header Compression (`HPACK`) + Server Push (mostly deprecated). *Still suffers **TCP-level HoL blocking** if 1 TCP packet drops!*
- **HTTP/3:** Runs over **QUIC (built on UDP!)** — independent streams so 1 dropped packet only stalls that stream, plus 0-RTT/1-RTT fast TLS 1.3 handshake!

### 3. WebSockets vs. REST vs. GraphQL vs. gRPC
- **WebSockets (`ws://` / `wss://`):** Upgrades HTTP into a persistent **full-duplex** TCP channel (server pushes to client anytime—Chat, Live Tickers, Multiplayer Games).
- **REST:** HTTP + JSON over resource URLs; cacheable, universal, easy for public APIs (can over-fetch/under-fetch).
- **GraphQL:** Single endpoint where client asks for exact fields needed (solves over-fetching, harder HTTP caching & N+1 query risk).
- **gRPC:** HTTP/2 + **Protobuf** (binary, strongly typed, ~5–10x faster/smaller than JSON); gold standard for internal **microservice-to-microservice** communication.

### 4. Classic Application Protocols
- **FTP** (Ports 20/21: File transfer) | **SMTP** (Port 25/587: *Sending* email) | **POP3** (Downloads & deletes from server) vs **IMAP** (Syncs email folders across devices).

---

## 🎯 Question Progression

1. **Foundation:** Contrast `401 Unauthorized` vs `403 Forbidden`, and `PUT` vs `POST` (Idempotency).
2. **Core:** Contrast **HTTP/1.1 vs HTTP/2 vs HTTP/3** (Multiplexing & QUIC solving TCP HoL blocking).
3. **Core:** When would you choose **WebSockets** vs **Polling** vs **gRPC**?

---

## 🏆 Mastery Criteria

- [ ] Recall key HTTP status codes and Idempotency rules (`GET/PUT/DELETE` yes, `POST` no).
- [ ] Explain HTTP/1.1 $\rightarrow$ HTTP/2 $\rightarrow$ HTTP/3 evolution and REST vs GraphQL vs gRPC.

---

## ➡️ Next Step

Move to **[Pattern 02: DNS, DHCP, CDN & URL-to-Webpage](./Pattern-02-DNS-DHCP-CDN-and-URL-to-Webpage.md)**!

