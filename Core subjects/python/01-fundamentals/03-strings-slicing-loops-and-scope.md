# 03 — Strings, Slicing, LEGB Scope & `*args` / `**kwargs`

> Master $O(N)$ string building (`"".join()`), reverse/step slicing, Python's **LEGB variable lookup**, and flexible unpacking via `*args` and `**kwargs`.

---

## 1. Strings & Slicing

- **`str` is Immutable:** Like Java, `s += "x"` in a loop copies the growing string repeatedly ($O(N^2)$). Build characters in a `list` and call **`"".join(parts)`** ($O(N)$!).
- **Slicing (`seq[start:stop:step]`):** `start` inclusive, `stop` exclusive. Creates a **shallow copy** (`nums[:]` copies a list; `s[::-1]` reverses a string/list). Note: out-of-range slice indices never crash (`"hi"[:100]` $\rightarrow$ `"hi"`).

---

## 2. Variable Scope: LEGB & `UnboundLocalError`

Python resolves names in strict order: **L**ocal $\rightarrow$ **E**nclosing (outer function) $\rightarrow$ **G**lobal (module) $\rightarrow$ **B**uilt-in (`len`, `max`).

### The `UnboundLocalError` Trap
```python
x = 10
def broken():
    print(x)  # 💥 UnboundLocalError! (Python sees `x = 20` below at compile time,
    x = 20    #    marks `x` as LOCAL for the whole function, so `print(x)` reads unassigned local!)
```
- Use **`global x`** to reassign module globals, or **`nonlocal x`** to reassign an enclosing function's variable (common in DFS counters!).

---

## 3. `*args`, `**kwargs` & Unpacking

- `*args` packs extra positional arguments into a **`tuple`**.
- `**kwargs` packs extra keyword arguments into a **`dict`**.
- **Order Rule:** `(positional, *args, keyword_only, **kwargs)`.
- **Unpacking:** `a, *mid, b = [1, 2, 3, 4]` $\rightarrow$ `a=1, mid=[2, 3], b=4`; `func(*my_list, **my_dict)` unpacks into call arguments!

---

## 🏆 Mastery Criteria

- [ ] Replace loop `+=` string concatenation with `"".join(...)`.
- [ ] Explain why `print(x); x = 1` throws `UnboundLocalError` when `x` exists globally.
- [ ] Write and unpack `*args` and `**kwargs` functions cleanly.

---

**Next:** [Module 02 — Object-Oriented Python & MRO](../02-oop/README.md)

