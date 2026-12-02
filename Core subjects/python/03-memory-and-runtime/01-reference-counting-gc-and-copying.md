# 01 — Reference Counting, Cyclic GC, Copying & Recursion Limit

> CPython combines **instant Reference Counting** (deterministic cleanup when `refcount == 0`) with a **Generational Cyclic GC** that hunts unreachable reference cycles.

---

## 1. Primary Mechanism: Reference Counting

Every CPython object tracks `ob_refcnt`:
- Incremented when bound to a variable, passed to a function, or placed in a list/dict.
- Decremented when a variable goes out of scope, is reassigned, or `del` runs.
- When `refcount` hits **`0`**, memory is freed **immediately**!

### Why Reference Counting Alone Fails (Reference Cycles!)
```python
a = []; b = []
a.append(b); b.append(a)
del a; del b  # Neither refcount hits 0 (each has refcount = 1 from the other!) -> Memory leak without Cyclic GC!
```
CPython's **Generational Cyclic GC** (3 generations: Gen 0, 1, 2) periodically scans container objects (`list`, `dict`, custom objects) to detect and reclaim isolated unreachable cycles! *(Note: `sys.getrefcount(x)` returns count + 1 because passing `x` into `getrefcount` adds a temporary parameter reference!).*

---

## 2. Shallow Copy vs. Deep Copy

- **Assignment (`b = a`):** Both names point to the **exact same object** (`id(a) == id(b)`).
- **Shallow Copy (`a.copy()`, `a[:]`, `copy.copy(a)`):** Creates a **new outer container**, **but copies references to the nested inner objects!**
  - *Classic DSA Trap:* `grid = [[0] * 3] * 3` creates **3 references to the SAME inner list**! `grid[0][0] = 1` mutates **ALL 3 rows**! Always write `[[0] * 3 for _ in range(3)]`!
- **Deep Copy (`copy.deepcopy(a)`):** Recursively copies outer AND all nested mutable objects (`id`s differ at every level).

---

## 3. Call Stack & `RecursionError` (Critical for DSA in Python!)

Python does **NOT** perform Tail Call Optimization, and its default call stack limit is **`1000` frames** (`sys.getrecursionlimit()`).
- In Graph/Tree DFS over $10^5$ nodes, recursive DFS hits **`RecursionError`**!
- **Fixes:** Convert DFS to an **iterative `stack`** (safest!) or increase `sys.setrecursionlimit(200_000)` carefully.

---

## 🏆 Mastery Criteria

- [ ] Explain why CPython uses both Reference Counting AND Generational Cyclic GC.
- [ ] Contrast Assignment vs Shallow Copy vs Deep Copy and spot `[[0] * m] * n` immediately.
- [ ] Explain Python's 1000-frame recursion limit in DSA DFS problems.

---

**Next:** [Module 04 — Built-in Data Structures & Internals](../04-data-structures/README.md)

