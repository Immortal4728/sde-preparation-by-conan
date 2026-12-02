# 🎯 Exercises 01 — Python Fundamentals

> Solve before checking [Solutions](./solutions/01-fundamentals-solutions.md).

1. **Trace Output:**
   ```python
   def tricky(a, b=[]):
       b.append(a)
       return b
   x = tricky(1)
   y = tricky(2, [])
   z = tricky(3)
   print(x, y, z)
   ```
2. **Trace `+=` vs `+`:** Why does `a = [1]; b = a; a += [2]` affect `b`, whereas `a = [1]; b = a; a = a + [2]` does NOT?
3. **Blank Editor:** Write `reverse_words(s: str) -> str` handling multiple spaces cleanly in $O(N)$ without `+=` in loops.

