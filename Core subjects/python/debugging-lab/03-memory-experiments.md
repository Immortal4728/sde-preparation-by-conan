# 🧪 Debugging Lab 03 — Memory, GC & Copy Experiments

1. **Nested Grid Shallow-Multiplication Bug:** Run `g = [[0]*3]*3; g[0][1] = 9; print(g)` and print `[id(r) for r in g]`. Fix with list comprehension and verify distinct `id`s.
2. **Shallow vs Deep Copy:** Run `copy.copy` vs `copy.deepcopy` on `{"user": [1, 2]}` and mutate the nested list.
3. **`sys.getrefcount`:** Create `x = object()`, print `sys.getrefcount(x)`, bind `y = x`, and watch the count jump.

