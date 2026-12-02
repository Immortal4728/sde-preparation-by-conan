# 🧱 Module 02: Object-Oriented Programming (High Priority)

> Understand OOP in Java not as textbook buzzwords, but as **object creation lifecycles, Stack-to-Heap reference graphs, dynamic dispatch, and clean extensibility.**

---

## 🗺️ Module Structure

| Document | Focus | Key Question Answered |
|---|---|---|
| [01 — Classes, Objects, Constructors & `this`](./01-classes-objects-constructors-and-this.md) | Object creation lifecycle, constructors, overloading, `this()`, arrays of objects | *"What exact steps execute during `new User(...)`, and why does `new User[3]` still throw NPE?"* |
| [02 — `static`, Inheritance, `super` & Overriding](./02-static-inheritance-super-and-overriding.md) | `static` vs instance, `extends`, `super()`, overriding rules, `toString()`, method hiding | *"Why can't `static` methods be overridden, and in what order do parent/child constructors run?"* |
| [03 — Encapsulation, Abstraction, Polymorphism & Composition](./03-encapsulation-abstraction-and-polymorphism.md) | Access modifiers, abstract classes vs interfaces, runtime dispatch, Composition vs Aggregation | *"How does `Animal a = new Dog(); a.speak();` resolve at runtime, and why prefer Composition?"* |

---

## 🧪 Hands-On Practice

- **Debugging Experiments:** [Debugging Lab 02 — OOP Experiments](../debugging-lab/02-oop-experiments.md)
- **Blank-Editor Challenges:** [Exercises 02 — OOP Challenges](../exercises/02-oop-challenges.md)

---

## 🏆 Module Mastery Checklist

- [ ] Trace object creation, constructor chaining (`this()` / `super()`), and `static` vs instance execution order.
- [ ] Explain why `static` methods have no `this` and exhibit method hiding instead of overriding.
- [ ] Contrast compile-time overloading vs runtime overriding (including field non-polymorphism).
- [ ] Choose cleanly between `abstract class`, `interface`, and Composition (`HAS-A`) vs Inheritance (`IS-A`).

