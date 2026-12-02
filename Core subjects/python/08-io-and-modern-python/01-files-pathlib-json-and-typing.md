# 01 — File I/O, `pathlib`, JSON & Modern Pythonic Idioms

---

## 1. File I/O & `pathlib.Path`

```python
from pathlib import Path

log_path = Path("logs") / "app.log"   # Cross-platform `/` join (beats os.path.join!)

# Memory-safe streaming (O(1) RAM — never `f.readlines()` on multi-GB files!)
with log_path.open("r", encoding="utf-8") as f:
    error_count = sum(1 for line in f if "ERROR" in line)
```
- **Always specify `encoding="utf-8"`** on text files (Windows defaults to `cp1252`, breaking UTF-8 text!).
- **`json` quick rule:** `json.load(file)` / `json.dump(obj, file)` work on **file objects**; `json.loads(s)` / `json.dumps(obj)` work on **strings**.

---

## 2. Modern Pythonic Idioms (Interview Clean Code)

- **`enumerate(items)`:** Never write `for i in range(len(items)):` when you need both index and value!
- **`zip(a, b)`:** Pair multiple iterables lazily (`zip(keys, vals, strict=True)` in Python 3.10+ catches length mismatches!).
- **`any()` / `all()`:** Short-circuiting boolean checks (`any(x > 0 for x in nums)` stops at the first match!).
- **Type Hints (`def f(x: int) -> str | None:`):** Enforced by `mypy`/IDEs, **not** at runtime by CPython!
- **`match-case` (Python 3.10+):** Structural pattern matching for destructuring dicts/tuples/enums cleanly.

---

## 🏆 Mastery Criteria

- [ ] Read large files in $O(1)$ memory using `with path.open(..., encoding="utf-8")`.
- [ ] Explain `json.load` vs `json.loads` and replace `range(len(...))` loops with `enumerate` and `zip`.

---

**Next:** [Optional Topics](../optional-topics/README.md)

