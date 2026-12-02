# ☕ Module 01: Java Fundamentals

> Build an accurate mental model of how Java compiles, stores primitives vs. references, passes arguments **strictly by value**, and handles immutable `String` objects.

---

## 🎯 Module Scope

This module skips trivial syntax hand-holding and focuses directly on the execution mechanics that explain **why** Java behaves the way it does in interviews and DSA:

| Document | Core Focus | Key Question Answered |
|---|---|---|
| [01 — JVM, Bytecode & Execution](./01-jvm-bytecode-and-execution.md) | `javac`, `.class` bytecode, JDK vs JRE vs JVM, JIT basics | *"What actually happens between writing `Main.java` and CPU execution?"* |
| [02 — Types, Variables & Pass-by-Value](./02-types-variables-and-pass-by-value.md) | 8 primitives, overflow, casting, stack/heap refs, **pass-by-value** | *"Why can a method mutate an array element I passed, yet fail to reassign my variable?"* |
| [03 — Strings, Immutability & String Pool](./03-strings-immutability-and-string-pool.md) | `String` immutability, String Pool, `==` vs `.equals()`, `StringBuilder` | *"Why is `+=` inside a loop $O(N^2)$ and why does `String` refuse to mutate in-place?"* |
| [04 — Arrays, Methods, Overloading & Scope](./04-arrays-methods-overloading-and-scope.md) | Operators/short-circuiting, 1D/2D arrays, overloading, scope, varargs | *"How does Java resolve overloaded calls and store 2D arrays in Heap memory?"* |

---

## 🧪 Hands-On Lab & Exercises

- **Debugging Experiments:** [01 — Fundamentals Lab](../debugging-lab/01-fundamentals-experiments.md)
- **Blank-Editor Challenges:** [01 — Fundamentals Exercises](../exercises/01-fundamentals-challenges.md)

---

## 🏆 Module Mastery Checklist

- [ ] Explain JDK vs JRE vs JVM and why bytecode + JIT achieve portability without pure interpreter overhead.
- [ ] Trace primitive vs reference assignments and method calls across Stack frames and Heap objects.
- [ ] Predict integer overflow, floating-point imprecision, and automatic `byte`/`short`/`char` promotion.
- [ ] Explain `String` immutability (security, thread-safety, caching/hashing) and replace $O(N^2)$ loop concatenation with `StringBuilder`.

