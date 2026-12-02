# 01 — Exceptions, `else`/`finally` & `with` Context Managers

---

## 1. Exception Hierarchy & `try / except / else / finally`

- **`BaseException`** $\rightarrow$ `SystemExit`, `KeyboardInterrupt`, **`Exception`** (all normal app errors like `ValueError`, `KeyError`, `TypeError`, `OSError`).
- **Rule:** **NEVER** write bare `except:` or `except BaseException:`—it catches `Ctrl+C` (`KeyboardInterrupt`) and `sys.exit()`! Always catch `except Exception as e:` or a specific exception.
- **What `else:` Does:** Runs **only if NO exception occurred inside `try:`** (keeps non-risky follow-up code out of `try:` so you don't accidentally catch unrelated errors!).
- **`finally:`** Always executes (cleanup), even if `try`/`except` returns—so never put `return` inside `finally` (it masks active exceptions!).
- **EAFP vs LBYL:** Python prefers **`try: return d[k] except KeyError:` (EAFP)** over `if k in d: return d[k]` (LBYL — avoids double hash lookup and avoids TOCTOU race conditions on files!).

---

## 2. Context Managers (`with` Protocol)

Any object implementing **`__enter__(self)`** and **`__exit__(self, exc_type, exc_val, exc_tb)`** (or decorated with `@contextlib.contextmanager`) guarantees cleanup on exit—even if an exception occurs!

```python
from contextlib import contextmanager

@contextmanager
def managed_timer(label: str):
    start = time.perf_counter()
    try:
        yield  # Body of `with` block runs here
    finally:
        print(f"{label}: {time.perf_counter() - start:.4f}s")
```

---

## 🏆 Mastery Criteria

- [ ] Explain why bare `except:` is dangerous and when `else:` runs in `try/except/else/finally`.
- [ ] Write a custom Context Manager using both class (`__enter__`/`__exit__`) and `@contextmanager`.

---

**Next:** [Module 06 — Iterators, Generators & Decorators](../06-iterators-generators-and-decorators/README.md)

