# 🗺️ SDE-1 Python Curriculum Roadmap & Scope

> **Strict Scope Rule:** Every topic here exists because it directly impacts SDE-1 interviews, clean DSA coding in Python, or backend debugging.

---

## 📚 Curated Modules

- **01 — Python Fundamentals:** Execution (`.py` $\rightarrow$ `.pyc` bytecode $\rightarrow$ PVM), dynamic & strong typing, object references, pass-by-assignment, mutability, mutable default argument trap, `is` vs `==`, strings, slicing, LEGB scope, `*args`/`**kwargs`
- **02 — OOP & MRO:** `__new__` vs `__init__`, `self`, instance vs class attributes, `@classmethod`/`@staticmethod`, inheritance, `super()`, Diamond Problem & MRO (C3), dunder methods (`__repr__`, `__str__`, `__eq__`, `__hash__`), name mangling, `@property`, `ABC`, `Protocol`, `@dataclass`
- **03 — Memory & Runtime:** Reference counting, cyclic GC, `RecursionError`, shallow vs deep copy
- **04 — Data Structures & Internals:** `list` vs `tuple`, `deque`, comprehensions, `dict` hash tables & insertion order, `set`, hashability, `defaultdict`, `Counter`, `heapq`, `bisect`
- **05 — Exceptions & Context Managers:** Hierarchy, `try/except/else/finally`, EAFP vs LBYL, custom exceptions, `with` (`__enter__`/`__exit__`)
- **06 — Iterators, Generators & Decorators:** Iteration protocol, lazy `yield` generators, closures & late binding, `@decorator`, `functools.wraps`, `@lru_cache`
- **07 — Concurrency & GIL:** GIL internals, I/O-bound (`threading` / `asyncio`) vs CPU-bound (`multiprocessing`), `ThreadPoolExecutor` / `ProcessPoolExecutor`
- **08 — File I/O & Modern Idioms:** `with open()`, `pathlib.Path`, `json`, type hints, `enumerate`/`zip`, `match-case`

---

## 🚫 Explicitly Excluded
- GUI libraries (Tkinter, PyQt), game dev (Pygame)
- Web frameworks (Django, FastAPI, Flask — backend framework scope)
- Data science / ML libraries (NumPy, Pandas, PyTorch)
- Deep CPython C-API / Cython extensions

