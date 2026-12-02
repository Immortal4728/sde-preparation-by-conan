# 🚚 Transport Layer: TCP & UDP — Patterns & Fundamentals

> Process-to-process delivery via **Ports**. Master why TCP guarantees reliability (at the cost of handshakes and congestion control) while UDP trades reliability for raw speed.

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: TCP vs UDP, Handshake & Sockets](./Pattern-01-TCP-vs-UDP-Handshake-and-Sockets.md) | TCP vs UDP, 3-Way Handshake, 4-Way Termination, Ports, Socket flow | *"How does TCP establish and tear down a connection, and when do I pick UDP over TCP?"* |
| [Pattern 02: Flow Control & Congestion Control](./Pattern-02-Flow-Control-and-Congestion-Control.md) | Sliding Window (`rwnd`), Slow Start, AIMD (`cwnd`), Fast Retransmit/Recovery | *"How does TCP avoid overwhelming either the receiver OR the internet routers?"* |

