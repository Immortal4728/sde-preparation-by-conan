# 🐍 Module 01: Python Fundamentals

> Build an accurate mental model of Python's **name-to-object binding** (there are no C-style "boxes" holding values—variables are sticky-note names attached to objects on the Heap!).

---

## 🗺️ Module Structure

| Document | Core Focus | Key Question Answered |
|---|---|---|
| [01 — Execution, Bytecode & Dynamic Typing](./01-execution-bytecode-and-dynamic-typing.md) | `.py` $\rightarrow$ `.pyc` bytecode $\rightarrow$ PVM, dynamic vs strong typing, `id()`/`type()`, interning | *"Is Python purely interpreted, and how can it be both dynamically AND strongly typed?"* |
| [02 — References, Mutability & Pass-by-Assignment](./02-references-mutability-and-pass-by-assignment.md) | Mutable vs immutable, `is` vs `==`, pass-by-object-reference, **mutable default arg bug** | *"Why does `def add_item(x, lst=[]):` leak items across completely separate function calls?"* |
| [03 — Strings, Slicing, Scope & `*args`/`**kwargs`](./03-strings-slicing-loops-and-scope.md) | `str` immutability & `"".join()`, slicing `[start:stop:step]`, LEGB scope, `*args`/`**kwargs` | *"Why does reading an outer variable work until you assign to it inside a function (`UnboundLocalError`)?"* |

---

## 🧪 Hands-On Practice

- **Debugging Experiments:** [Debugging Lab 01](../debugging-lab/01-fundamentals-experiments.md)
- **Blank-Editor Challenges:** [Exercises 01](../exercises/01-fundamentals-challenges.md)

