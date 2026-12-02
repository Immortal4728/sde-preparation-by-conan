# 02 — Inheritance, MRO (Diamond Problem) & Dunder Methods

> Python supports **multiple inheritance** natively. To avoid Diamond Problem ambiguity, Python computes a strict deterministic lookup order called **MRO (Method Resolution Order)** via **C3 Linearization**.

---

## 1. The Diamond Problem & C3 MRO (`Class.__mro__`)

```text
      [ A ]
     /     \
   [ B ]  [ C ]
     \     /
      [ D ]      D.__mro__ -> (D, B, C, A, object)
```
- **Rule:** MRO searches left-to-right depth-first **while ensuring a parent never appears before all its children** (unlike naive DFS!).
- **Cooperative `super()`:** `super()` does **NOT** mean "call my direct parent"—it means **"call the NEXT class in `type(self).__mro__`!"** So inside `B`, `super().ping()` actually calls `C.ping()` when called on a `D` instance, ensuring `A.ping()` runs **exactly once**!

---

## 2. Essential Dunder (Magic) Methods

| Method | Purpose | Interview Trap / Rule |
|---|---|---|
| **`__repr__` vs `__str__`** | `__repr__`: unambiguous dev/debug string (`repr(x)`); `__str__`: user-friendly (`print(x)`) | Always implement `__repr__` first—if `__str__` is missing, Python falls back to `__repr__`! |
| **`__eq__` & `__hash__`** | `a == b` and `hash(a)` for `dict`/`set` keys | **Defining `__eq__` without `__hash__` automatically sets `__hash__ = None` (making your class UNHASHABLE!)** |
| **`__len__` / `__bool__`** | `len(obj)` and truthiness (`if obj:`) | If `__bool__` is absent, Python checks `__len__() != 0` |
| **`__call__`** | Makes an instance callable like a function (`obj(x)`) | Great for stateful decorators & callable strategies |

---

## 🏆 Mastery Criteria

- [ ] Predict MRO order for diamond hierarchies and explain why `super()` delegates along `__mro__`.
- [ ] Contrast `__repr__` vs `__str__` and explain why overriding `__eq__` sets `__hash__` to `None`.

---

**Next:** [03 — Encapsulation, ABC, Protocols & Dataclasses](./03-encapsulation-abc-and-dataclasses.md)

