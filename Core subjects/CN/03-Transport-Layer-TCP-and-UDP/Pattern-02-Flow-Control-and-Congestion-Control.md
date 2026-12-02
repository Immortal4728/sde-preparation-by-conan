# Pattern 2: Flow Control & Congestion Control

> Don't confuse them! **Flow Control** protects the *receiver's RAM buffer*; **Congestion Control** protects the *network routers in between*.

---

## Core Technical Intuition

### 1. Flow Control — Sliding Window (`rwnd`)
- Receiver advertises how many free bytes remain in its receive buffer (**Receive Window `rwnd`**) inside every `ACK`.
- Sender keeps up to `rwnd` unacknowledged bytes "in flight" simultaneously (pipelining instead of slow Stop-and-Wait!).
- If receiver buffer fills (`rwnd = 0`), sender pauses until receiver drains data and sends a window update.

### 2. Congestion Control — Congestion Window (`cwnd`)
Actual bytes sender can send $= \min(\text{rwnd}, \text{cwnd})$.
```text
cwnd
 ▲        / (AIMD: +1 MSS per RTT - Congestion Avoidance)
 │       /
 │      /  <-- ssthresh (Slow Start Threshold)
 │     /
 │    /  (Slow Start: EXPONENTIAL x2 per RTT!)
 │   /
 └──┴──────────────────────────────────► Time (RTT)
```
1. **Slow Start:** Starts small (`cwnd = 1–10 MSS`), **doubles (`x2`) every RTT** until hitting `ssthresh` or packet loss!
2. **Congestion Avoidance (AIMD):** **Additive Increase** (`+1 MSS` per RTT), **Multiplicative Decrease** (cuts `cwnd` in half on loss!).
3. **Fast Retransmit & Fast Recovery:** Receiving **3 Duplicate ACKs** means 1 packet dropped while later packets still arrived (mild congestion!) $\rightarrow$ retransmit immediately *without* waiting for timeout, and halve `cwnd` (instead of dropping all the way to `1`!). A full **Timeout** drops `cwnd` back to `1` (severe congestion).

---

## 🎯 Question Progression

1. **Foundation:** What is the exact difference between **Flow Control** and **Congestion Control**?
2. **Core:** Trace `cwnd` through **Slow Start**, **AIMD**, and **3 Duplicate ACKs (Fast Retransmit)** vs **Timeout**.
3. **Interview Hidden:** Why does a brand-new HTTPS file download start slow for the first few milliseconds even on a 1 Gbps fiber line?
   - *Hint:* **TCP Slow Start**! It probes bandwidth starting from a small initial `cwnd` and doubles each RTT.

---

## 🏆 Mastery Criteria

- [ ] Contrast Flow Control (`rwnd`) vs Congestion Control (`cwnd`).
- [ ] Explain Slow Start, AIMD, and 3-Duplicate-ACK Fast Retransmit cleanly.

---

## ➡️ Next Step

Move to **[Section 04: Application Layer & Web Protocols](../04-Application-Layer-and-Web/README.md)**!

