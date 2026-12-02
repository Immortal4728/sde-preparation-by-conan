# 📦 Module 06: Java Collections Framework (Critical)

> Master the data structures that power both **DSA coding rounds** and **Java backend engineering**—understanding exact internal storage, time/memory trade-offs, resizing, and the #1 interview topic: **`HashMap` internals**.

---

## 🗺️ Module Structure

| Document | Core Focus | Key Question Answered |
|---|---|---|
| [01 — Collections Hierarchy, `Iterator` & `List` (`ArrayList` vs `LinkedList`)](./01-collection-hierarchy-and-lists.md) | `Iterable`/`Iterator`, fail-fast traps, `ArrayList` resizing, `LinkedList` memory cost | *"Why does `ArrayList` beat `LinkedList` almost everywhere, and why does removing in `for-each` crash?"* |
| [02 — `HashMap` Internals & `Map` Variants](./02-hashmap-internals-and-map-variants.md) | `HashMap` hashing, buckets, collisions, `0.75` resizing, Java 8 treeification, `LinkedHashMap`, `TreeMap` | *"Trace `map.put(k, v)` step-by-step and explain what happens when a key's fields mutate!"* |
| [03 — `Set`, `Queue`/`PriorityQueue` & `Comparable` vs `Comparator`](./03-sets-queues-priorityqueue-and-sorting.md) | `HashSet`, `LinkedHashSet`, `TreeSet`, `ArrayDeque`, `PriorityQueue`, sorting | *"How is `HashSet` built on `HashMap`, and how do you avoid overflow in Java `Comparator`s?"* |

---

## 🧪 Hands-On Practice

- **Debugging Experiments:** [Debugging Lab 06 — Collections Experiments](../debugging-lab/06-collections-experiments.md)
- **Blank-Editor Challenges:** [Exercises 06 — Collections Challenges](../exercises/06-collections-challenges.md)

---

## 🏆 Module Mastery Checklist

- [ ] Draw the Collection and Map hierarchies (`Iterable -> Collection -> List/Set/Queue`; separate `Map` tree).
- [ ] Explain `ArrayList` dynamic growth, $O(1)$ amortized append, and why `Iterator.remove()` prevents `ConcurrentModificationException`.
- [ ] Trace `HashMap` `put`/`get` (hashing, `(n - 1) & hash`, collision chaining, `equals()`/`hashCode()`, `0.75` resize, Java 8 treeification).
- [ ] Explain `HashSet` backing (`HashMap` + dummy value), `PriorityQueue` binary heap bounds, and `TreeMap`/`TreeSet` Red-Black Tree $O(\log N)$ ordering.
- [ ] Write overflow-safe `Comparator` lambdas cleanly.

