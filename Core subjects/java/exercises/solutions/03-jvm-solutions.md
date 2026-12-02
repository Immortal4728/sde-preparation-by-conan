# ✅ Solutions & Reasoning — 03 JVM & Memory

---

## Challenge 1
- **None of `Obj1`, `Obj2`, or `Obj3` are eligible for GC at `POINT X`!**
- **Reasoning:** Even though `a` and `b` were set to `null`, active local variable `c` (on `main`'s Stack frame) still points to `Obj3`, which points to `Obj2` (`c.next = b`), which points to `Obj1` (`b.next = a`). All 3 remain reachable from GC Root `c`! Setting `c = null` would immediately make all 3 (including the `Obj1 <-> Obj2` cycle) eligible for GC.

## Challenge 2
1. **`StackOverflowError`:** Mutual infinite recursion (`Department.toString()` $\rightarrow$ `Employee.toString()` $\rightarrow$ `Department.toString()` $\dots$) fills the thread's call stack.
2. **`OutOfMemoryError: Java heap space`:** An unbounded `static` cache keeps every cached `byte[]` reachable from a GC Root forever until Heap capacity exhausts.

## Challenge 3
Objects allocated inside `createObjects()` whose references are **not** returned or stored in static/external objects become eligible for GC the instant `createObjects()` returns and its stack frame is popped!

