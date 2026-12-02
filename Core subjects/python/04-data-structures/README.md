# 📦 Module 04: Built-in Data Structures & Internals (Critical)

> Master Python's workhorse data structures for both **DSA interviews** and **backend performance**—knowing exact $O(1)$ vs $O(N)$ traps (`list.pop(0)`, `x in list` vs `x in set`, `heapq` min-heap negation, and `dict` open addressing).

---

## 🗺️ Module Structure

| Document | Core Focus | Key Question Answered |
|---|---|---|
| [01 — `list`, `tuple`, Slicing & `collections.deque`](./01-list-tuple-and-slicing-internals.md) | `list` over-allocation, `tuple` immutability, comprehensions, `deque` for BFS | *"Why is `list.pop(0)` $O(N)$ and why does `collections.deque` drop it to $O(1)$?"* |
| [02 — `dict`, `set`, `heapq` & `bisect`](./02-dict-set-and-hash-internals.md) | `dict` open addressing & 3.7+ insertion order, `hash()`, `defaultdict`/`Counter`, `heapq`, `bisect` | *"How does Python `dict` avoid collisions without linked-list chaining, and why can't `list` be a `dict` key?"* |

---

## 🧪 Hands-On Practice

- **Debugging Experiments:** [Debugging Lab 04](../debugging-lab/04-data-structures-experiments.md)
- **Blank-Editor Challenges:** [Exercises 04](../exercises/04-data-structures-challenges.md)

