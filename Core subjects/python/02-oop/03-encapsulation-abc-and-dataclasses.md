# 03 — Encapsulation, ABC, Duck Typing, Protocols & Dataclasses

> Python favors **Duck Typing** (*"If it walks like a duck and quacks like a duck, it's a duck"*) backed by **`@property`** encapsulation, **`abc.ABC`**, static **`Protocol`**s, and concise **`@dataclass`**es.

---

## 1. Encapsulation (`_x`, `__x` Name Mangling & `@property`)

- **`_balance` (Single underscore):** Convention meaning *"internal/private — don't touch directly."*
- **`__balance` (Double underscore):** Triggers **Name Mangling** (`_Account__balance`) to prevent accidental attribute collisions in subclasses—NOT cryptographic security!
- **`@property`:** Exposes controlled validation while keeping clean `acc.balance` dot-access syntax (instead of Java-style `getBalance()`/`setBalance()`).

---

## 2. Duck Typing vs. `abc.ABC` vs. `typing.Protocol`

- **Duck Typing:** Functions accept any object implementing `.pay()`, regardless of inheritance!
- **`abc.ABC` + `@abstractmethod`:** Enforces nominal inheritance and prevents instantiating incomplete base classes (`TypeError` at `obj = Base()`).
- **`typing.Protocol` (Structural Typing):** Gives static type-checker safety (mypy/IDEs) **without** requiring classes to inherit from a base interface!

---

## 3. `@dataclass` (Modern Python Data Carriers)

```python
from dataclasses import dataclass, field

@dataclass(frozen=True)  # Generates __init__, __repr__, __eq__, AND __hash__ (immutable!)
class Point:
    x: int
    y: int
    tags: tuple[str, ...] = field(default_factory=tuple) # Safe mutable/collection default!
```
*(Never write `tags: list = []` on a `@dataclass`—Python raises `ValueError: mutable default`! Use `field(default_factory=list)`).*

---

## 🏆 Mastery Criteria

- [ ] Explain `_name` vs `__name` (name mangling) and implement `@property` with setter validation.
- [ ] Contrast Duck Typing, `abc.ABC`, and `typing.Protocol`.
- [ ] Write a `@dataclass(frozen=True)` safely with `field(default_factory=...)`.

---

**Next:** [Module 03 — Memory, GC & Copying](../03-memory-and-runtime/README.md)

