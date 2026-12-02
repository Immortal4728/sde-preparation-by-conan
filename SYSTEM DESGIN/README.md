# 🏗️ SDE-1 System Design (LLD & HLD) Roadmap

You don't become good at System Design by memorizing 25 Parking Lot codebases or copying Netflix architecture diagrams.
You become good by learning to **recognize requirements, spot the coupling or scaling bottleneck, and compose the exact right patterns yourself.**

**A pattern-first roadmap for mastering Low-Level Design (LLD) and High-Level Design (HLD) under SDE-1 interview pressure.**

---

## The Path

### Part A — Low-Level Design (LLD & Machine Coding)
| | Section | Focus |
|---|---|---|
| 01 | [OOP Design Foundations](./01-OOP-Design-Foundations/) | Foundation: Contracts, Immutability, Composition vs Inheritance |
| 02 | [SOLID Principles](./02-SOLID-Principles/) | SRP, OCP, LSP, ISP, DIP in practice |
| 03 | [Creational Design Patterns](./03-Creational-Design-Patterns/) | Singleton, Builder, Factory, Abstract Factory, Prototype |
| 04 | [Structural & Behavioral Patterns](./04-Structural-and-Behavioral-Patterns/) | Strategy, State, Observer, Decorator, Proxy, Adapter, Command, CoR |
| 05 | [Machine Coding Case Studies](./05-Machine-Coding-Problems/) | Parking Lot, BookMyShow, Splitwise, Elevator, LRU, Rate Limiter (24-Problem Map) |

### Part B — High-Level Design (HLD & Distributed Systems)
| | Section | Focus |
|---|---|---|
| 06 | [Scale Estimation & Networking](./06-Scale-Estimation-and-Networking/) | Back-of-Envelope Math, L4/L7 Load Balancers, CDN, Consistent Hashing |
| 07 | [Caching & Storage Decisions](./07-Caching-and-Storage-Decisions/) | Cache-Aside/Write-Back, Redis, Stampede, SQL vs NoSQL, Sharding |
| 08 | [Async Messaging & Resiliency](./08-Async-Messaging-and-Resiliency/) | Kafka/SQS, Rate Limiting, Circuit Breaker, Idempotency Keys |
| 09 | [Distributed Primitives & Observability](./09-Distributed-Primitives-and-Observability/) | Snowflake IDs, Distributed Locks, Raft Overview, ELK/Prometheus |
| 10 | [Classic HLD Case Studies](./10-Classic-HLD-Case-Studies/) | URL Shortener, Chat, Feed, Notifications, Payments, Uber (25-Problem Map) |

**10 sections. One path. No filler.**

---

You start by learning why rigid classes and monolithic servers break.

Then you learn the LLD and HLD patterns that isolate change and absorb load.

Eventually, the labels disappear.

An unfamiliar prompt arrives.
No pattern is named.

You clarify scope and constraints.
Find the coupling, concurrency, or scale bottleneck.
Recognize the underlying pattern.
Choose the right abstraction or architecture.
Explain the trade-offs.
Code or diagram it cleanly.

That's the skill this roadmap is building.

---

## The System

**📚 LLD & HLD Curriculum** — this repository  
Learn the design patterns, concurrency safeguards, distributed building blocks, and canonical case studies.

**⚡ Bottleneck & Pattern Selection** — [How to spot coupling/scale bottlenecks and select patterns](./interview-execution/HOW-TO-DESIGN-AND-SELECT-PATTERNS.md)  
Learn why naive designs break and how to upgrade them systematically.

**🎯 Interview Execution** — [Deploy everything under live 45-minute interview pressure](./interview-execution/README.md)  
Step-by-step Machine Coding + HLD execution loop, think-aloud templates, and practice modes.

These are supporting layers. Not extra theory.

---

## The Loop

```
Clarify → Model Entities/Flow → Spot Bottleneck → Recognize Pattern → Check Trade-offs → Design/Code → Walk Through Edge Cases
```

Blank whiteboard. Zero memorized boilerplate. Pure engineering reasoning.

---

> **The syllabus ends here. The real work begins here.**

10 sections · SDE-1 focused · Pattern first

