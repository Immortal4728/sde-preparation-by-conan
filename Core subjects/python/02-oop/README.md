# 🧱 Module 02: Object-Oriented Python & MRO (High Priority)

> Understand how Python constructs objects (`__new__` vs `__init__`), resolves multiple inheritance cleanly (**MRO / C3 Linearization**), implements operator/equality dunder methods, and enforces contracts via **Duck Typing, ABCs, Protocols & `@dataclass`**.

---

## 🗺️ Module Structure

| Document | Core Focus | Key Question Answered |
|---|---|---|
| [01 — Classes, `__init__`, `self` & Attributes](./01-classes-init-self-and-attributes.md) | `__new__` vs `__init__`, `self`, instance vs class attrs, `@classmethod` vs `@staticmethod` | *"Why does mutating a mutable class attribute affect every object, while assigning `obj.x = ...` shadows it?"* |
| [02 — Inheritance, MRO & Dunder Methods](./02-inheritance-mro-and-dunder-methods.md) | Multiple inheritance, `super()`, MRO (`__mro__`), `__repr__` vs `__str__`, `__eq__`/`__hash__` | *"How does Python solve the Diamond Problem using C3 MRO and cooperative `super()`?"* |
| [03 — Encapsulation, ABC, Protocols & Dataclasses](./03-encapsulation-abc-and-dataclasses.md) | `_` vs `__` name mangling, `@property`, `abc.ABC`, Duck Typing & `Protocol`, `@dataclass` | *"When do you pick Duck Typing/`Protocol` over `ABC`, and how do `@dataclass`es remove boilerplate?"* |

---

## 🧪 Hands-On Practice

- **Debugging Experiments:** [Debugging Lab 02](../debugging-lab/02-oop-experiments.md)
- **Blank-Editor Challenges:** [Exercises 02](../exercises/02-oop-challenges.md)

