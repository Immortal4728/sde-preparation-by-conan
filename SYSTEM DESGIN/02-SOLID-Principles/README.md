# 🏛️ SOLID Principles — Patterns & Fundamentals

> Asked in **every** LLD round. Master how S-O-L-I-D turns brittle, unmaintainable monolith classes into clean, modular, plug-and-play components.

---

## 📖 Essential Vocabulary (Read First!)

| Letter | Principle | One-Line Rule |
|:------:|-----------|---------------|
| **S** | Single Responsibility (SRP) | One class = **one reason to change** (one cohesive job) |
| **O** | Open/Closed (OCP) | **Open** for extension (new classes), **Closed** for modification (existing tested code) |
| **L** | Liskov Substitution (LSP) | Subtypes must honor the parent's behavioral promises without throwing surprises |
| **I** | Interface Segregation (ISP) | Many **small focused interfaces** beat one fat kitchen-sink interface |
| **D** | Dependency Inversion (DIP) | High-level business logic depends on **Interfaces**, not concrete classes |

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: SRP, OCP & DIP](./Pattern-01-SRP-OCP-and-DIP.md) | Splitting god-classes, eliminating `if-else` switches, Dependency Injection | *"How do I add a new payment/pricing/notification type without editing existing classes?"* |
| [Pattern 02: LSP & ISP](./Pattern-02-LSP-and-ISP.md) | Fixing broken subtype hierarchies and bloated interfaces | *"Why does `Square extends Rectangle` break LSP, and how do I split fat interfaces?"* |

