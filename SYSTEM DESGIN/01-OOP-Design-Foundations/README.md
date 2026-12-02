# 🧱 OOP Design Foundations — Patterns & Fundamentals

> Before writing a single Design Pattern or Machine Coding class, master **how objects own state, expose safe contracts, and form relationships without creating tangled spaghetti.**

---

## 📖 Essential Vocabulary (Read First!)

| Term | Rule / Meaning | Example |
|------|---------------|---------|
| **Cohesion** | How strongly methods/fields inside 1 class belong together (**High Cohesion = Good**) | `OrderValidator` only validates orders |
| **Coupling** | How tightly Class A depends on internal details of Class B (**Low Coupling = Good**) | `OrderService` depends on `PaymentGateway` interface, not `StripeClient` |
| **Association** | "Uses-A" — two independent objects interact (`Doctor` $\leftrightarrow$ `Patient`) | Deleting `Doctor` leaves `Patient` alive |
| **Aggregation** | Weak "Has-A" — container holds items with **independent lifetimes** (`Playlist` $\diamond\rightarrow$ `Song`) | Deleting `Playlist` leaves `Song` alive |
| **Composition** | Strong "Has-A" — parent **owns** child lifetime (`Order` $\blacklozenge\rightarrow$ `OrderItem`) | Deleting `Order` destroys `OrderItem` |

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: Encapsulation, Contracts & Immutability](./Pattern-01-Encapsulation-Abstraction-and-Contracts.md) | Protecting invariants, Abstract Class vs Interface, Immutable Value Objects | *"How do I prevent callers from corrupting object state or tying code to concrete classes?"* |
| [Pattern 02: Composition Over Inheritance & Relationships](./Pattern-02-Composition-Over-Inheritance-and-Relationships.md) | Why deep inheritance breaks, Composition/Delegation, UML lifetimes | *"Should Class B extend Class A (`IS-A`), or hold Class A as a field (`HAS-A`)?"* |

