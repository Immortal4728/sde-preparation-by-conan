# ⚡ Module 06: Iterators, Generators & Decorators (High Priority)

> Process gigabyte-scale streams in **$O(1)$ memory** using lazy **`yield` generators**, and wrap functions cleanly using **Closures & `@decorators`** without breaking metadata or falling into late-binding loop traps.

---

## 🗺️ Module Structure

| Document | Core Focus | Key Question Answered |
|---|---|---|
| [01 — Iterators & Lazy Generators (`yield`)](./01-iterators-generators-and-yield.md) | `__iter__`/`__next__`, `StopIteration`, `yield`, generator expressions vs list comps | *"How can `(x*x for x in range(10**9))` take almost zero RAM?"* |
| [02 — Closures, Decorators & `@lru_cache`](./02-closures-and-decorators.md) | First-class functions, closures, **late-binding loop bug**, `@decorator`, `functools.wraps`, `@lru_cache` | *"Why do `[lambda: i for i in range(5)]` functions all return `4`?"* |

---

## 🧪 Hands-On Practice

- **Debugging Experiments:** [Debugging Lab 06](../debugging-lab/06-generators-decorators-experiments.md)
- **Blank-Editor Challenges:** [Exercises 06](../exercises/06-generators-decorators-challenges.md)

