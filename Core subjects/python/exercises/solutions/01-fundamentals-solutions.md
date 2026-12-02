# ✅ Solutions — 01 Fundamentals

1. **`x = [1, 3]`, `y = [2]`, `z = [1, 3]`** — `tricky(1)` and `tricky(3)` share the same default list object, whereas `tricky(2, [])` passed a fresh list. (`x` and `z` point to the exact same default list!).
2. `a += [2]` calls `list.__iadd__` (**in-place mutation**); `a = a + [2]` creates a **new list** and rebinds `a`, leaving `b` on `[1]`.
3. `return " ".join(reversed(s.split()))` (splits on arbitrary whitespace, reverses in $O(N)$, joins in $O(N)$).

