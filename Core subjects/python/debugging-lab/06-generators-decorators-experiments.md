# 🧪 Debugging Lab 06 — Generators & Decorators

1. **Generator Exhaustion:** Create `g = (x * 2 for x in range(3))`; convert `list(g)` twice—observe `[0, 2, 4]` then `[]`!
2. **Late-Binding Loop Bug:** Run `fs = [lambda: i for i in range(4)]; print([f() for f in fs])` and fix with `lambda i=i: i`.
3. **Timing Decorator:** Write `@timed` using `time.perf_counter()` + `@functools.wraps` and check `my_func.__name__` with and without `@wraps`.

