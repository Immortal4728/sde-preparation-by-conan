# 🧪 Debugging Lab 02 — OOP & MRO Experiments

1. **Class vs Instance Attribute Mutation:** Create `class Bag: items = []`, instantiate `b1 = Bag(); b2 = Bag()`, append to `b1.items`, and print `b2.items` and `Bag.__dict__`.
2. **Inspecting Diamond MRO:** Build `A`, `B(A)`, `C(A)`, `D(B, C)` each printing its name then calling `super().ping()`. Print `D.__mro__` and observe why `A` runs only once!
3. **Broken Hashability:** Define `__eq__` on `class Key` without `__hash__` and try inserting `Key()` into a `set`—observe `TypeError: unhashable type`.

