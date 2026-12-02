# 🧠 Module 03: Memory Management, GC & Copying (High Priority)

> Understand how CPython reclaims memory immediately via **Reference Counting**, cleans up cycles via **Generational Cyclic GC**, and why **Shallow vs. Deep Copy** breaks nested structures.

---

## 🗺️ Module Structure

| Document | Core Focus | Key Question Answered |
|---|---|---|
| [01 — Reference Counting, Cyclic GC & Copying](./01-reference-counting-gc-and-copying.md) | Ref counting (`sys.getrefcount`), Cyclic GC, `copy.copy` vs `copy.deepcopy`, `RecursionError` | *"If Reference Counting frees memory instantly at 0, why does Python ALSO need a Cyclic Garbage Collector?"* |

---

## 🧪 Hands-On Practice

- **Debugging Experiments:** [Debugging Lab 03](../debugging-lab/03-memory-experiments.md)
- **Blank-Editor Challenges:** [Exercises 03](../exercises/03-memory-challenges.md)

