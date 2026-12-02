# 🧠 Module 03: JVM & Memory Fundamentals (High Priority)

> Understand what the JVM actually does when loading classes, pushing stack frames, allocating objects on the Heap, reclaiming unreachable memory, and throwing `StackOverflowError` vs `OutOfMemoryError`.

---

## 🎯 Module Scope (SDE-1 Calibrated)

No deep GC tuning flag trivia (`-XX:G1ReservePercent`). Focus strictly on the runtime model needed for debugging and interviews:

| Document | Core Focus | Key Question Answered |
|---|---|---|
| [01 — Class Loading, Initialization & Runtime Areas](./01-class-loading-initialization-and-runtime-areas.md) | ClassLoader, static init, Stack vs Heap, Stack frames, Metaspace, JIT | *"Where do local variables, references, objects, and class metadata live at runtime?"* |
| [02 — Garbage Collection, Reachability & Memory Errors](./02-garbage-collection-reachability-and-memory-errors.md) | Object lifecycle, GC Roots & reachability, memory leaks, `StackOverflowError` vs `OutOfMemoryError` | *"How can a garbage-collected language like Java still leak memory?"* |

---

## 🧪 Hands-On Practice

- **Debugging Experiments:** [Debugging Lab 03 — JVM & Memory Experiments](../debugging-lab/03-jvm-experiments.md)
- **Blank-Editor Challenges:** [Exercises 03 — JVM & Memory Challenges](../exercises/03-jvm-challenges.md)

---

## 🏆 Module Mastery Checklist

- [ ] Trace Class Loading (Loading $\rightarrow$ Linking $\rightarrow$ Initialization) and explain lazy class loading.
- [ ] Explain Thread Stack frames vs Shared Heap vs Metaspace conceptually.
- [ ] Explain Reachability & GC Roots (why circular references between unreachable objects are still collected).
- [ ] Diagnose `StackOverflowError` vs `OutOfMemoryError` and explain 3 real Java memory leak patterns.

