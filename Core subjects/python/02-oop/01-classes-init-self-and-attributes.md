# 01 — Classes, `__init__`, `self` & Attributes

> Python objects store their attributes dynamically inside an instance dictionary (`__dict__`). Understanding attribute lookup (**Instance $\rightarrow$ Class $\rightarrow$ Base Classes**) explains class-attribute bugs and method binding immediately.

---

## 1. `__new__` vs. `__init__` & `self`

1. **`__new__(cls, ...)`:** **Allocates** and returns the new blank object instance (used rarely—e.g. Singletons or subclassing immutables like `int`/`tuple`).
2. **`__init__(self, ...)`:** **Initializes** the already-created object (`return None`).
3. **`self`:** Simply the explicit first parameter receiving the current instance (`u.greet()` translates to `User.greet(u)`).

---

## 2. Class Attributes vs. Instance Attributes (Classic Trap!)

```python
class Dog:
    tricks = []  # ❌ SHARED mutable class attribute!
    def __init__(self, name):
        self.name = name  # Instance attribute (stored in self.__dict__)
    def learn(self, t):
        self.tricks.append(t) # Mutates Dog.tricks for ALL dogs!
```
- **Lookup Rule:** Reading `obj.attr` searches `obj.__dict__` first, then `Class.__dict__`, then MRO parent classes.
- **Shadowing Trap:** `obj.count = 5` creates a *new instance attribute* on `obj` without changing `Class.count`—whereas `obj.tricks.append(...)` mutates the shared `Class.tricks`! Always initialize mutable per-object data inside `__init__`.

---

## 3. Instance Method vs. `@classmethod` vs. `@staticmethod`

| Method Type | First Param | Can Access Instance (`self`)? | Can Access Class (`cls`)? | Use For |
|---|---|---|---|---|
| **Instance Method** | `self` | ✅ | ✅ (`type(self)`) | Normal object behavior |
| **`@classmethod`** | `cls` | ❌ | ✅ | **Alternative constructors** (`User.from_json(data)`) that work cleanly with subclasses! |
| **`@staticmethod`** | *(None)* | ❌ | ❌ | Utility helper logically grouped inside the class |

---

## 🏆 Mastery Criteria

- [ ] Contrast `__new__` vs `__init__` and explain `obj.method()` $\rightarrow$ `Class.method(obj)`.
- [ ] Explain why mutable class attributes leak across instances and contrast `@classmethod` vs `@staticmethod`.

---

**Next:** [02 — Inheritance, MRO & Dunder Methods](./02-inheritance-mro-and-dunder-methods.md)

