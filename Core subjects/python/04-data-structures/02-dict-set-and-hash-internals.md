# 02 — `dict`, `set`, Hashability, `heapq` & `bisect`

> Understand why `dict` preserves **insertion order** since Python 3.7 while keeping $O(1)$ lookup, why **`list` isn't hashable**, and how **`heapq`** and **`bisect`** power Python DSA.

---

## 1. `dict` & `set` Internals

- **Open Addressing + Compact Table (Python 3.7+):** Instead of Java's bucket linked lists, CPython `dict` uses **open addressing (probing)** over a dense indices array pointing into a compact sequential entries array (`[hash, key, value]`).
  - **Result:** Less memory, better CPU cache locality, **AND guaranteed insertion order preservation!**
  - Average $O(1)$ for `get`/`set`/`in`/`del`; resizes at ~$\frac{2}{3}$ load factor.
- **Hashability Rule:** A key must implement **`__hash__()`** (constant across lifetime) and **`__eq__()`**.
  - Immutable types (`int`, `str`, `tuple` of immutables, `frozenset`) are hashable.
  - Mutable containers (`list`, `dict`, `set`) explicitly set `__hash__ = None` $\rightarrow$ **`TypeError: unhashable type`**.
- **Safe Lookups:** `d.get(k, 0)` avoids `KeyError`; **`d.setdefault`** / **`collections.defaultdict(list)`** / **`collections.Counter(arr)`** simplify grouping & frequency counting cleanly.

---

## 2. `heapq` (Priority Queue) & `bisect` (Binary Search)

- **`heapq` (Min-Heap in-place on a normal `list`):**
  - `heapq.heapify(arr)` $\rightarrow$ **$O(N)$** linear time!
  - `heapq.heappush(h, x)` / `heapq.heappop(h)` $\rightarrow$ **$O(\log N)$**.
  - **Max-Heap in Python:** `heapq` only provides a Min-Heap—push **`-x`** (or `(-priority, tie_breaker, item)` tuples!) and negate on pop!
- **`bisect` (`bisect_left` / `bisect_right`):** $O(\log N)$ binary search insertion indices on sorted lists (exact equivalent of C++ `lower_bound` / `upper_bound`).

---

## 🏆 Mastery Criteria

- [ ] Contrast Python `dict` (compact open addressing + ordered) vs Java `HashMap` (bucket chaining/RB-tree).
- [ ] Use `defaultdict`, `Counter`, `heapq` (including Max-Heap `-x`), and `bisect_left`/`bisect_right` cleanly in DSA.

---

**Next:** [Module 05 — Exceptions & Context Managers](../05-exception-handling-and-context-managers/README.md)

