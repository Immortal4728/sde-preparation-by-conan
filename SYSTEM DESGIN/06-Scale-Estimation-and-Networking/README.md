# ⚖️ Scale Estimation & Networking — Patterns & Fundamentals

> Before drawing boxes on a System Design whiteboard, know **how many requests/sec a system handles**, **how traffic reaches stateless servers**, and **how Consistent Hashing partitions traffic without chaos.**

---

## 📖 Back-of-the-Envelope Cheat Sheet (Memorize These 5 Numbers!)

| Metric | Rule of Thumb | Quick Calculation |
|--------|--------------|-------------------|
| **Seconds per Day** | $\approx 86,400 \approx \mathbf{10^5}$ | $1\text{M requests/day} \approx 12\text{ RPS}$ (peak $\approx 3\times = 36\text{ RPS}$) |
| **Storage Units** | $10^3$ KB $\rightarrow$ $10^6$ MB $\rightarrow$ $10^9$ GB $\rightarrow$ $10^{12}$ TB | $100\text{M}$ rows $\times 1\text{ KB} = 100\text{ GB}$ |
| **Latency Numbers** | RAM: `~100 ns` · Redis: `< 1 ms` · SSD Read: `~0.1 ms` · DB Index Query: `~2–10 ms` · Cross-continent Network: `~100 ms` | RAM is ~$1000\times$ faster than Disk! |
| **Single Server Limits** | App server: `~5k–20k RPS` · SQL DB: `~5k–10k writes/sec` · Redis: `~100k ops/sec` | Tells you *when* 1 box isn't enough! |

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: Stateless Scaling, Load Balancers & CDN](./Pattern-01-Stateless-Scaling-Load-Balancers-and-CDN.md) | Horizontal/Vertical, Stateless Sessions, L4 vs L7 Load Balancers, Pull/Push CDN | *"How do we scale app servers from 10 RPS to 100,000 RPS without losing user sessions?"* |
| [Pattern 02: Consistent Hashing & API Gateway](./Pattern-02-Consistent-Hashing-and-API-Gateway.md) | `hash % N` failure, Hash Ring + Virtual Nodes, API Gateway, REST vs GraphQL vs gRPC vs WebSockets | *"How do distributed caches/shards minimize data movement when nodes join or crash?"* |

