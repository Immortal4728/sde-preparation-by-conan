# 02 — `HashMap` Internals & `Map` Variants

> `HashMap` is the single most frequently asked Java Collections topic in SDE-1 interviews. You must be able to trace **`put(k, v)`**, **`get(k)`**, **collisions**, **resizing**, **Java 8 treeification**, and **why mutable keys break maps**.

---

## 1. How `HashMap<K, V>` Works Under the Hood

`HashMap` stores key-value entries (`Node<K, V>`) inside an internal bucket array (`Node<K, V>[] table`, default capacity **`16`**, always a power of `2`).

```text
Bucket Array (`table`, size = 16):
  [0] -> null
  [1] -> [Node: hash, "apple", 10, next] ──► [Node: hash, "kiwi", 20, null]   (Collision chain!)
  [2] -> null
  ...
  [7] -> (Converted to Red-Black Tree if chain length >= 8 AND capacity >= 64!)
```

### Step-by-Step Trace: `map.put(key, value)`
1. **Compute & Spread Hash:**
   - If `key == null`, hash is `0` (always goes to bucket `0`! `HashMap` allows **1 `null` key** and multiple `null` values).
   - Otherwise computes `h = key.hashCode()`, then XORs upper bits into lower bits (`h ^ (h >>> 16)`) so high hash bits still affect small table indices.
2. **Find Bucket Index:**
   - `index = (table.length - 1) & hash` *(Bitwise AND works like `% table.length` because `table.length` is always a power of `2`!)*.
3. **Insert or Handle Collision:**
   - **Bucket empty:** Place new `Node` directly in `table[index]`.
   - **Bucket non-empty (Collision!):** Walk the linked list / tree in that bucket:
     - For each node, check: **`node.hash == hash && (node.key == key || key.equals(node.key))`**
     - Notice **`hash` + `==` short-circuit first**, then **`equals()`**! If matched, **overwrite value** and return old value.
     - Otherwise append new node to the end of the bucket.
4. **Java 8+ Treeification (DoS & Degenerate Collision Protection):**
   - If a single bucket's linked list grows to **`TREEIFY_THRESHOLD = 8`** **AND** `table.length >= 64` (`MIN_TREEIFY_CAPACITY`), that bucket converts into a **Red-Black Tree**—improving worst-case bucket search from **$O(N)$ to $O(\log N)$**! (If `table.length < 64`, it resizes the table first instead).
5. **Load Factor & Resizing (`0.75`):**
   - Default `loadFactor = 0.75f` (`threshold = 16 * 0.75 = 12`).
   - When `size > threshold`, `HashMap` **doubles** capacity (`16 -> 32 -> 64`) and redistributes nodes into the new table! *(Note: `0.75` balances space vs collision probability).*

---

## 2. Why Keys Should Be Immutable (`String`, `Integer`)

Suppose you use a mutable `User` object as a `HashMap` key, then change `user.setName("Bob")`:
- `user.hashCode()` changes!
- `map.get(user)` now hashes to a **different bucket**—returning `null` even though the entry is still sitting inside the map (memory leak + lost lookup!).

---

## 3. Comparing `Map` Implementations

| Implementation | Internal Structure | Ordering | `null` Keys? | Complexity (`get`/`put`) | When to Use |
|---|---|---|---|---|---|
| **`HashMap`** | Array + List/RB-Tree | Unordered | 1 `null` key | **$O(1)$ avg** | Default general-purpose lookup (90% of DSA & backend) |
| **`LinkedHashMap`** | `HashMap` + Doubly Linked List | **Insertion order** (or **Access order**!) | 1 `null` key | **$O(1)$ avg** | Order-preserving maps & **LRU Cache** (`accessOrder = true`) |
| **`TreeMap`** | **Red-Black Tree** | **Sorted by Key** (`Comparable` / `Comparator`) | **No `null` keys** | **$O(\log N)$** | Range queries (`floorKey`, `ceilingKey`, `subMap`) & sorted keys |

---

## 🏆 Mastery Criteria

- [ ] Trace `map.put(k, v)` and `map.get(k)` including `(n - 1) & hash`, `hash`/`equals` checks, and overwrite behavior.
- [ ] Explain Load Factor `0.75`, $2\times$ resizing, and Java 8 Treeification (`8` / `64`).
- [ ] Explain why mutable keys break `HashMap` and contrast `HashMap` vs `LinkedHashMap` vs `TreeMap`.

---

**Next:** [03 — `Set`, `Queue`/`PriorityQueue` & `Comparable` vs `Comparator`](./03-sets-queues-priorityqueue-and-sorting.md)

