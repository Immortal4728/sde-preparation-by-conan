# 📎 Optional & Reference Topics (Python SDE-1 Situational)

---

## 1. `__slots__` (Memory Optimization)
Normally every Python object creates a dynamic `__dict__` hash table (~100+ bytes overhead per instance). Adding `__slots__ = ("x", "y")` removes `__dict__`, cutting RAM usage dramatically when holding millions of tiny objects (e.g., graph/tree nodes) and blocking accidental dynamic attributes!

## 2. Virtual Environments (`venv` / `uv` / `pip`)
Isolate per-project dependencies (`python -m venv .venv`) so two projects needing different package versions never conflict in global site-packages.

## 3. Metaclasses (Conceptual Only)
Everything in Python is an object—including **classes**, which are instances of `type`! A metaclass (`class Meta(type):`) customizes class creation itself (mostly used inside frameworks like ORMs/Pydantic; in normal application code, prefer `__init_subclass__` or class decorators).

