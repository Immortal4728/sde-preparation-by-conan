# 01 — Execution, Bytecode, PVM & Dynamic Typing

> Python compiles source code into **bytecode (`.pyc`)** and runs it on the **Python Virtual Machine (PVM)**. Every single value—including integers, functions, and classes—is a full Heap object.

---

## 1. How CPython Executes Your Code

```text
  [ app.py ]  ──(CPython Compiler)──►  [ Bytecode (.pyc in __pycache__) ]  ──►  [ PVM Eval Loop ]
```
- Python is **not** purely line-by-line source interpreted! CPython compiles `.py` into portable stack-based bytecode first, caching imported modules in `__pycache__/*.pyc`, then executes bytecode instructions inside the **PVM**.
- You can inspect Python bytecode directly using `import dis; dis.dis(my_func)`.

---

## 2. Dynamically Typed AND Strongly Typed

| Property | Meaning | Python Example |
|---|---|---|
| **Dynamic Typing** | Variables (**names**) have no fixed type; the **object** on the Heap owns the type at runtime | `x = 10` then `x = "hi"` is valid |
| **Strong Typing** | Python refuses implicit unsafe cross-type coercions (unlike JS!) | `"5" + 2` throws **`TypeError`**, NOT `"52"`! |

---

## 3. Everything Is an Object (`id()`, `type()`, Interning)

In C, `int x = 10` stores `10` in a memory slot named `x`.
In Python, **`x = 10` creates an `int` object `10` on the Heap and binds the label `x` to it**:
- `type(x)` $\rightarrow$ `<class 'int'>`
- `id(x)` $\rightarrow$ unique integer identity (in CPython, its Heap memory address).
- **Small Int & String Interning:** CPython pre-allocates small integers (`-5` to `256`) and identifier-like strings (`"hello"`) for speed, **but never rely on `is` for value comparison** (always use `==`!).

---

## 🏆 Mastery Criteria

- [ ] Explain why `"5" + 2` raises `TypeError` (Dynamic + Strong typing).
- [ ] Explain `.py` $\rightarrow$ `.pyc` bytecode $\rightarrow$ PVM execution and inspect a function with `dis.dis`.

---

**Next:** [02 — References, Mutability & Pass-by-Assignment](./02-references-mutability-and-pass-by-assignment.md)

