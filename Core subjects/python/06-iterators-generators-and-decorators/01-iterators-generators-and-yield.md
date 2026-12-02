# 01 — Iterators & Lazy Generators (`yield`)

> A `list` materializes every item in RAM upfront ($O(N)$ space). A **Generator** pauses execution on `yield` and computes **one item at a time on demand** ($O(1)$ space).

---

## 1. The Iteration Protocol

- **Iterable:** Any object implementing `__iter__()` (returns an Iterator — e.g., `list`, `str`, `dict`).
- **Iterator:** Any object implementing `__iter__()` (returns `self`) AND **`__next__()`** (returns next item or raises `StopIteration`).
- **Exhaustion Trap:** An Iterator (including Generators!) can be iterated **only ONCE**. A second `for` loop yields nothing!

---

## 2. `yield` Generators & Generator Expressions

```python
def read_large_log(path):
    with open(path) as f:
        for line in f:
            if "ERROR" in line:
                yield line  # Suspends frame state! Resumes on next()!
```
- **List Comprehension vs Generator Expression:**
  - `[x * 2 for x in range(10_000_000)]` $\rightarrow$ Allocates ~80MB+ list in RAM immediately.
  - `(x * 2 for x in range(10_000_000))` $\rightarrow$ Lazy generator object taking ~200 bytes!
- **`yield from sub_gen()`:** Cleanly delegates iteration into a nested sub-generator (e.g., yielding tree leaves recursively).

---

## 🏆 Mastery Criteria

- [ ] Contrast Iterable vs Iterator and explain why Generators exhaust after 1 pass.
- [ ] Write a lazy generator / generator expression for $O(1)$ space streaming.

---

**Next:** [02 — Closures, Decorators & `@lru_cache`](./02-closures-and-decorators.md)

