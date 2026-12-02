# 🧪 Debugging Lab 01 — Python Fundamentals

1. **Mutable Default Exposure:** Run `def f(x, a=[]): a.append(x); return a`, call `f(1)` and `f(2)`, and print `f.__defaults__` to see the shared list object sitting on the function object itself!
2. **`+=` on `tuple` vs `list`:** Predict what happens on `t = ([1],); t[0] += [2]`! Run it: `TypeError` is raised, **yet `t[0]` STILL mutated to `[1, 2]`!** (Explain why using bytecode `dis.dis`!).
3. **`is` Interning Boundary:** Compare `a = 256; b = 256; a is b` vs `1000` in a `.py` script vs REPL (`python -i`).

