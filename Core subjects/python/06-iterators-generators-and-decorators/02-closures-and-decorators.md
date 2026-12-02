# 02 — Closures, Decorators & `@lru_cache`

> Functions are first-class objects in Python. Master **closures** (and their #1 loop trap), **`@decorator`** syntax sugar, **`functools.wraps`**, and DP memoization via **`@lru_cache`**.

---

## 1. Closures & The Late-Binding Loop Trap

A closure occurs when an inner function remembers variables from its enclosing scope (`__closure__`) even after the outer function returns.

```python
# ❌ CLASSIC LATE-BINDING TRAP:
funcs = [lambda: i for i in range(4)]
print([f() for f in funcs])  # [3, 3, 3, 3]! NOT [0, 1, 2, 3]!
# Why? `i` is looked up when `f()` is CALLED (after loop ends -> i == 3), NOT when defined!

# ✅ FIX: Bind `i` eagerly as a default parameter!
funcs = [lambda i=i: i for i in range(4)] # [0, 1, 2, 3]!
```

---

## 2. Decorators (`@dec` = `func = dec(func)`)

```python
from functools import wraps, lru_cache

def log_calls(func):
    @wraps(func)  # Preserves func.__name__, __doc__, and signature!
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@log_calls
def add(a, b): return a + b
```
- **Why `@wraps(func)`?** Without it, `add.__name__` becomes `"wrapper"`—breaking debuggers, docs, and frameworks!
- **Parameterized Decorators (`@retry(times=3)`):** Require **3 nested functions**: `retry(times)` $\rightarrow$ `decorator(func)` $\rightarrow$ `wrapper(*args, **kwargs)`.
- **`@lru_cache(maxsize=None)` / `@cache`:** Built-in memoization decorator—turns exponential top-down recursion (Fibonacci/DP) into $O(\text{states})$! *(Arguments must be hashable!).*

---

## 🏆 Mastery Criteria

- [ ] Explain why `[lambda: i for i in range(4)]` prints `[3, 3, 3, 3]` and fix it.
- [ ] Write a decorator supporting `*args`/`**kwargs` with `@wraps` (and parameterized 3-level decorator).

---

**Next:** [Module 07 — Concurrency, GIL & Asyncio](../07-concurrency-and-gil/README.md)

