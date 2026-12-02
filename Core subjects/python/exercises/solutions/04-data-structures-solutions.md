# ✅ Solutions — 04 Data Structures

1. Use `counts = Counter(nums)`; maintain Min-Heap of `(freq, val)` of size $K$ via `heapq.heappush`/`heappop`, or `heapq.nlargest(k, counts, key=counts.get)`.
2. `sorted(items, key=lambda x: (-x[0], x[1]))` — negating numeric `score` sorts descending while `name` stays ascending!
3. Even though the outer container is a `tuple`, it contains a mutable `list` (`[2]`), so the tuple itself is **unhashable** (`tuple.__hash__` hashes every element inside!).

