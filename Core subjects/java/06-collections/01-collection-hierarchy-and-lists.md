# 01 — Collections Hierarchy, `Iterator` & `List` (`ArrayList` vs `LinkedList`)

> Knowing `List.add()` isn't enough. You must understand **fail-fast iterators**, **`ArrayList`'s internal array resizing**, and why **`LinkedList` is usually slower than `ArrayList` even for middle inserts**.

---

## 1. The Hierarchy (Notice `Map` Is Separate!)

```text
          Iterable<T>
               │
         Collection<T>                        Map<K, V>  (Separate! Key-Value pairs)
        /      │      \                      /    │     \
     List     Set    Queue / Deque       HashMap LinkedHashMap TreeMap
```
- **Why does `Map` NOT extend `Collection`?** Because `Collection` holds single elements (`add(E)`), while `Map` stores key-value pairs (`put(K, V)`). You iterate a `Map` via `.keySet()`, `.values()`, or `.entrySet()`.

---

## 2. `Iterable`, `Iterator` & `ConcurrentModificationException`

Every `Collection` implements `Iterable<T>`, which provides an `Iterator<T>` (`hasNext()`, `next()`, `remove()`). Enhanced `for-each` loops compile down to an `Iterator`!

### The Fail-Fast Trap
```java
List<Integer> nums = new ArrayList<>(List.of(1, 2, 3, 4));
for (Integer n : nums) {
    if (n == 2) nums.remove(n); // 💥 ConcurrentModificationException!
}
```
- **Why?** `ArrayList` tracks an internal `modCount`. When `nums.remove()` modifies the list directly instead of going through the `Iterator`, `modCount != expectedModCount` and the fail-fast iterator aborts immediately!
- **Fixes:**
  1. `nums.removeIf(n -> n == 2);` *(Cleanest Java 8+)*
  2. Explicit `Iterator`: `Iterator<Integer> it = nums.iterator(); while (it.hasNext()) { if (it.next() == 2) it.remove(); }`

---

## 3. `ArrayList` vs. `LinkedList` (Internals & Trade-offs)

### `ArrayList` Internals
- Backed by a contiguous `Object[] elementData` array (default initial capacity `10` on first `add()`).
- **Resizing:** When full, allocates a new array **`1.5x` larger** (`oldCapacity + (oldCapacity >> 1)`) and copies elements via `Arrays.copyOf()`.
- **Amortized $O(1)$ Append:** Occasional $O(N)$ resize copies average out to $O(1)$ per `add()`! *(If size $N$ is known upfront—like in DSA—pass `new ArrayList<>(n)` to skip all resizing!).*

### `LinkedList` Internals
- Backed by a **Doubly Linked List** (`Node<E>` storing `item`, `prev`, `next` pointers).
- Every element allocates a separate `Node` object on the Heap (much higher memory overhead + poor CPU cache locality!).

| Operation | `ArrayList` | `LinkedList` | Winner in Practice |
|---|---|---|---|
| `get(index)` | **$O(1)$** | $O(N)$ | `ArrayList` |
| `add(element)` (end) | **$O(1)$ amortized** | $O(1)$ | `ArrayList` (less memory/GC) |
| `add(0, elem)` / `remove(0)` | $O(N)$ (shift elements) | **$O(1)$** | `ArrayList` vs `ArrayDeque` (use `ArrayDeque` for queues!) |
| Middle insert at known index | $O(N)$ shift | $O(N)$ traverse + $O(1)$ link | `ArrayList` (contiguous memory + cache wins!) |

### Subtle `ArrayList.remove()` Overloading Bug
`list.remove(2)` removes **index `2`**, while `list.remove(Integer.valueOf(2))` removes the **object `2`**!

---

## 🏆 Mastery Criteria

- [ ] Explain why `Map` does not extend `Collection`.
- [ ] Explain what triggers `ConcurrentModificationException` and fix it with `removeIf` or `Iterator.remove()`.
- [ ] Explain `ArrayList` $1.5\times$ resizing, amortized $O(1)$ append, and why `ArrayList` beats `LinkedList` on cache locality.

---

**Next:** [02 — `HashMap` Internals & `Map` Variants](./02-hashmap-internals-and-map-variants.md)

