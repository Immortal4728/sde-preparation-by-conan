# 01 — `list`, `tuple`, Slicing & `collections.deque`

> Python's `list` is **NOT** a linked list—it is a **contiguous dynamic array of object pointers**. Never use `list.pop(0)` for a BFS queue!

---

## 1. `list` vs. `tuple` Internals

- **`list`:** Dynamic array storing object references (`PyObject*`). Over-allocates extra capacity on resize so `append()` and `pop()` (at the end) are **$O(1)$ amortized**.
  - **The Hidden TLE Trap:** `lst.insert(0, x)`, `lst.pop(0)`, and `x in lst` are all **$O(N)$**!
- **`tuple`:** Immutable fixed-size array of object pointers. Smaller memory footprint, slightly faster creation, **hashable** (if all elements inside are hashable—making `(row, col)` tuples valid `dict`/`set` keys in Graph/DP problems!).
  - *Single-element tuple trap:* `(5)` is just `int(5)`—write **`(5,)`** with a trailing comma!

---

## 2. `collections.deque` (O(1) Ends for BFS & Sliding Windows)

Implemented in C as a **doubly-linked list of fixed-size memory blocks**:
- `dq.append(x)` / `dq.appendleft(x)` $\rightarrow$ **$O(1)$**
- `dq.pop()` / `dq.popleft()` $\rightarrow$ **$O(1)$**
- *Trade-off:* Random indexing `dq[i]` in the middle is $O(N)$! Use `deque` strictly for Queue/Stack/Deque ends.

---

## 3. Comprehensions & Sorting (`sort()` vs `sorted()`)

- **Comprehensions:** `[x * x for x in nums if x > 0]`, `{k: v for k, v in pairs}`, `{x for x in nums}`.
- **`list.sort()`** sorts **in-place** and returns **`None`** (common bug: `a = a.sort()` sets `a = None`!).
- **`sorted(iterable, key=..., reverse=...)`** works on any iterable and returns a **new list**. Python uses **Timsort** ($O(N \log N)$ worst, $O(N)$ on nearly-sorted, **stable**!).

---

## 🏆 Mastery Criteria

- [ ] State exact time complexities of `list` (`append`, `pop()`, `pop(0)`, `in`) vs `deque`.
- [ ] Explain why `(1, 2)` is a valid `dict` key while `[1, 2]` and `([1], 2)` raise `TypeError`.

---

**Next:** [02 — `dict`, `set`, `heapq` & `bisect`](./02-dict-set-and-hash-internals.md)

