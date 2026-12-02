# 03 — `Set`, `Queue`, `PriorityQueue` & Sorting (`Comparable` vs `Comparator`)

> Master uniqueness (`HashSet`), fast stack/queue operations (`ArrayDeque`), $O(\log N)$ heap selection (`PriorityQueue`), and overflow-safe custom sorting (`Comparable` / `Comparator`).

---

## 1. `Set` Implementations (How `HashSet` Actually Works)

`HashSet<E>` is **literally a thin wrapper around `HashMap<E, Object>`**!
- Every `set.add(e)` calls `map.put(e, PRESENT)` (where `PRESENT` is a shared dummy `new Object()`).
- That's why `HashSet` inherits all `HashMap` rules: $O(1)$ avg `add`/`contains`, allows one `null`, and relies completely on **`equals()` and `hashCode()`**!

| Implementation | Backing Structure | Ordering | Complexity |
|---|---|---|---|
| **`HashSet`** | `HashMap` | Unordered | **$O(1)$ avg** |
| **`LinkedHashSet`** | `LinkedHashMap` | Insertion order | **$O(1)$ avg** |
| **`TreeSet`** | `TreeMap` (Red-Black Tree) | Sorted (`Comparable`/`Comparator`) | **$O(\log N)$** (`floor()`, `ceiling()`, `first()`, `last()`) |

---

## 2. `Queue`, `Deque` & `PriorityQueue`

- **`ArrayDeque<E>`:** Resizable circular array. Faster and lighter than both `Stack` (legacy synchronized!) and `LinkedList` for **Queue (`offer`/`poll`/`peek`)** and **Stack (`push`/`pop`/`peek`)** operations ($O(1)$ amortized)!
- **`PriorityQueue<E>`:** Backed by a **Binary Heap** inside an `Object[]` array (default **Min-Heap**!).
  - `peek()` $\rightarrow$ $O(1)$
  - `offer()` / `poll()` $\rightarrow$ $O(\log N)$
  - `contains(x)` / `remove(x)` $\rightarrow$ **$O(N)$** linear scan!
  - **Max-Heap:** `new PriorityQueue<>(Comparator.reverseOrder())` or `new PriorityQueue<>((a, b) -> Integer.compare(b, a))`.
  - **Iteration Trap:** Iterating a `PriorityQueue` with `for-each` does **NOT** yield elements in sorted order—only repeated `.poll()` pops in priority order!

---

## 3. `Comparable` vs. `Comparator`

| Feature | `Comparable<T>` (`java.lang`) | `Comparator<T>` (`java.util`) |
|---|---|---|
| **Where implemented?** | Inside the entity class itself | External strategy / lambda |
| **Method** | `int compareTo(T other)` | `int compare(T o1, T o2)` |
| **Use case** | Single **natural ordering** (`String`, `Integer`) | Multiple custom sort orders (`bySalary`, `byName`) |

### The Classic DSA Integer Overflow Bug in Comparators
```java
// ❌ BROKEN if a = -2_000_000_000 and b = 2_000_000_000 (subtracts and OVERFLOWS!)
Arrays.sort(nums, (a, b) -> a - b);

// ✅ SAFE against integer overflow:
Arrays.sort(nums, (a, b) -> Integer.compare(a, b));
// Or: Comparator.comparingInt(...)
```

---

## 🏆 Mastery Criteria

- [ ] Explain how `HashSet` stores elements using `HashMap` + dummy value.
- [ ] Explain why `ArrayDeque` replaces legacy `Stack` and `LinkedList` for queues/stacks.
- [ ] State exact time complexities of `PriorityQueue` (`peek`, `offer`/`poll`, `remove(obj)`).
- [ ] Write `Comparable` and multi-field `Comparator`s without subtraction overflow.

---

**Next:** [Module 07 — Multithreading & Concurrency](../07-concurrency/README.md)

