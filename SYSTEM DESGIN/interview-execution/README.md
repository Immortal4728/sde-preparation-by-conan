# 🎯 System Design (LLD & HLD) Interview Execution System

> **The LLD & HLD curriculum is complete. This folder teaches you how to execute live under a 45-minute interview clock.**

---

## What This Folder Contains

| File | Purpose |
|---|---|
| [HOW-TO-DESIGN-AND-SELECT-PATTERNS.md](./HOW-TO-DESIGN-AND-SELECT-PATTERNS.md) | Naive Design $\rightarrow$ Bottleneck $\rightarrow$ Exact LLD/HLD Pattern Selector |
| [interview-execution.md](./interview-execution.md) | Complete 45-min Machine Coding & HLD Playbook + STAR Behavioral + Quick Card |

---

## The Mental Process (LLD & HLD Unified)

```text
Prompt Received ("Design X")
      ↓
Clarify Scope & Constraints (Entities/Use-cases for LLD · Users/QPS/Read-Write Ratio for HLD)
      ↓
Draft Naive / Minimal Baseline (Single class or Single Server + DB)
      ↓
Spot the Bottleneck (Coupling? Race Condition? Read Latency? Write Spike? Single Point of Failure?)
      ↓
Select Proven Pattern (Strategy/State/Observer · Redis/Kafka/Consistent Hashing/Sharding)
      ↓
Trace Core Flows & Edge Cases (Double booking, TTL expiry, Cache Stampede, Retries)
      ↓
Explain Trade-Offs Clearly
```

---

## Relationship to the Curriculum

| Section | Focus |
|---|---|
| [01–05 — Low-Level Design (LLD)](../01-OOP-Design-Foundations/README.md) | Encapsulation, SOLID, Creational/Structural/Behavioral Patterns, 24 Machine Coding Blueprints |
| [06–10 — High-Level Design (HLD)](../06-Scale-Estimation-and-Networking/README.md) | Estimation, LB/CDN/Consistent Hashing, Caching/DBs, Kafka/Resiliency, 25 Case Studies |

---

*The interview is not a test of memorized diagrams. It is a test of whether you can spot the bottleneck and justify every trade-off.*

