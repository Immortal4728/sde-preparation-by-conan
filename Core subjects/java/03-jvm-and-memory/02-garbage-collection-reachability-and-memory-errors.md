# 02 — Garbage Collection, Reachability & Memory Errors

> In Java you don't call `free()`. Instead, the Garbage Collector automatically reclaims **unreachable objects** on the Heap—which means memory leaks in Java happen when your code **accidentally keeps references alive**.

---

## 1. Object Lifecycle & Reachability (GC Roots)

An object is **alive** if it is reachable through a chain of references starting from any **GC Root**:
- Local variables and parameters currently on any active **Thread Stack**
- Active `Thread` objects
- Static variables referenced by loaded classes
- JNI native references

```text
GC ROOT (Stack Frame) ──► [ Object A ] ──► [ Object B ]    (Alive!)

[ Object C ] ◄──► [ Object D ]   (Circular cycle, NO path from any GC Root -> COLLECTED!)
```

### Classic Interview Myth: "Circular references cause memory leaks in Java."
**False!** That only breaks naive **reference counting** (not tracing GC). Java's tracing GC starts from GC Roots and marks everything reachable—an isolated cycle (`C <-> D`) is never marked, so it is safely collected!

---

## 2. How Garbage Collection Works Conceptually

1. **Mark & Sweep:** Traverse from GC Roots and mark live objects; reclaim everything unmarked. (Generational collectors optimize this using the **Weak Generational Hypothesis**: *most objects die young*—e.g., temporary loop objects or HTTP request DTOs—so Young Generation / Eden is collected quickly and frequently, while long-lived survivors move to Old Generation).
2. **Garbage Eligibility vs. Guaranteed Timing:** Setting `obj = null;` or letting a method return makes an object *eligible* for GC, **not immediately deleted**. `System.gc()` is only a hint to the JVM—never rely on it in production logic.

---

## 3. `StackOverflowError` vs. `OutOfMemoryError`

| Error (`java.lang.Error`) | Cause | Classic Trigger |
|---|---|---|
| **`StackOverflowError`** | Thread's call stack exceeds its maximum frame depth | Infinite recursion / missing base case (`void f() { f(); }`) or deep recursion ($N = 10^6$ in DFS) |
| **`OutOfMemoryError: Java heap space`** | Heap is full and GC cannot reclaim enough live objects | Unbounded `static` cache, reading a 5GB file into a `List`, creating objects in an infinite loop while retaining refs |

---

## 4. Real Java Memory Leak Patterns (SDE-1 High Yield)

1. **Unbounded `static` Collections:** A `static List` or `static Map` stays reachable from a loaded class forever—every inserted object lives until JVM shutdown.
2. **Unclosed Streams / DB Connections:** Holding open file/network handles without `try-with-resources` leaks OS resources (and sometimes wrapper objects).
3. **`HashMap` Keys Missing `equals()`/`hashCode()` (or Mutable Keys):** Inserting a new key instance every lookup when `equals`/`hashCode` aren't properly implemented causes duplicate entries to pile up forever instead of overwriting.
4. **Inner Class / Listener References:** Registering an observer/listener into a long-lived singleton without unregistering keeps the observer alive indefinitely.

---

## 🏆 Mastery Criteria

- [ ] Explain GC Roots and why circular references do NOT prevent Garbage Collection in Java.
- [ ] Diagnose `StackOverflowError` vs `OutOfMemoryError` from stack traces immediately.
- [ ] Name 3 realistic ways a Java backend can still suffer memory leaks despite GC.

---

**Next:** *(Module 04 — Important Java Language Concepts will be linked in Batch 2)*

