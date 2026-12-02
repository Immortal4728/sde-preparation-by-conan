# 02 — References, Mutability & Pass-by-Assignment

> Python passes **object references by value** ("call-by-object-reference"). Understanding **Rebinding (`x = ...`) vs. In-Place Mutation (`x.append(...)`)** prevents every aliasing and mutable-default bug.

---

## 1. Immutable vs. Mutable Types

| Immutable (Cannot edit object in-place) | Mutable (Can mutate object in-place) |
|---|---|
| `int`, `float`, `bool`, `str`, `tuple`, `frozenset`, `bytes` | `list`, `dict`, `set`, `bytearray`, custom classes |

```text
x = 5; x += 1   ──► Creates NEW int(6), moves label `x` to 6! (Original 5 untouched)
a = [1]; b = a; b.append(2) ──► Both `a` and `b` point to the SAME list -> `a` is now [1, 2]!
```

---

## 2. `is` vs. `==`

- **`==`:** Checks **value equality** (calls `__eq__`).
- **`is`:** Checks **object identity** (`id(a) == id(b)` — same object in memory!).
- **Golden Rule:** Use **`is`** *only* for singletons like **`x is None`** (`None`, `True`, `False`). Use **`==`** for numbers, strings, and collections!

---

## 3. Pass-by-Object-Reference & The #1 Python Interview Bug

### Function Parameter Trace
```python
def f(lst, num):
    lst.append(99)   # Mutates the SAME Heap list caller sees!
    lst = [0, 0]     # Rebinds ONLY local name `lst`! Caller untouched!
    num += 1         # int is immutable -> rebinds ONLY local `num`!
```

### The Mutable Default Argument Trap (`def f(items=[]):`)
```python
# ❌ BUG: Default `[]` is created ONCE at `def` time, NOT per function call!
def add_user(name, users=[]):
    users.append(name)
    return users

print(add_user("Alice")) # ['Alice']
print(add_user("Bob"))   # ['Alice', 'Bob']  <-- Unexpectedly retains Alice!

# ✅ FIX: Always default to `None`!
def add_user_safe(name, users=None):
    if users is None:
        users = []
    users.append(name)
    return users
```

---

## 🏆 Mastery Criteria

- [ ] Predict aliasing outcomes across rebinding (`=`) vs mutation (`.append()`, `+=` on `list` vs `int`).
- [ ] Explain **when** default arguments are evaluated and fix `def f(x=[]):` cleanly.
- [ ] Explain why `x is None` uses `is` while numbers/strings use `==`.

---

**Next:** [03 — Strings, Slicing, Scope & `*args`/`**kwargs`](./03-strings-slicing-loops-and-scope.md)

