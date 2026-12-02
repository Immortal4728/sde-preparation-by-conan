# 01 — Class Loading, Initialization & JVM Runtime Areas

> Understand how classes enter the JVM lazily, how each thread maintains its own call stack, and how the Heap and Metaspace separate live objects from class metadata.

---

## 1. Practical JVM Architecture & Class Loading

Classes are **not** all loaded at startup—the JVM loads a class **lazily on first active use** (creating an instance, calling a `static` method, accessing a non-constant `static` field, or running `main`).

```text
1. Loading         ──► ClassLoader finds `.class` bytes (Bootstrap -> Platform -> Application ClassLoader)
2. Linking:
   ├── Verify      ──► Bytecode Verifier ensures valid type/stack rules
   ├── Prepare     ──► Allocates static fields with DEFAULT values (0, false, null)
   └── Resolve     ──► Replaces symbolic references with direct references (may occur lazily)
3. Initialization  ──► Assigns actual static values & executes `static { ... }` blocks (ONCE, thread-safe!)
```

### Parent Delegation Model (Conceptually)
When your Application ClassLoader is asked to load `java.lang.String`, it delegates upward to `Platform` $\rightarrow$ `Bootstrap` ClassLoader first. This stops user code from accidentally replacing trusted core JDK classes!

---

## 2. Runtime Memory Areas (Where Things Live)

```text
      PRIVATE PER THREAD                          SHARED ACROSS ALL THREADS
┌─────────────────────────────┐         ┌─────────────────────────────────────────┐
│        THREAD STACK         │         │                  HEAP                   │
│  ┌───────────────────────┐  │         │  - All objects created with `new`       │
│  │ Frame: helper()       │  │         │  - Arrays & instance fields             │
│  │  local int n = 5      │  │         │  - String Pool                          │
│  ├───────────────────────┤  │         │  - Managed by Garbage Collector         │
│  │ Frame: main()         │  │         ├─────────────────────────────────────────┤
│  │  User u ──────────────┼──┼────────►│                METASPACE                │
│  └───────────────────────┘  │         │  (Conceptually: off-heap native memory) │
└─────────────────────────────┘         │  - Loaded class metadata & method info  │
                                        │  - Constant pool & static class metadata│
                                        └─────────────────────────────────────────┘
```

### Stack vs. Heap Summary
| Area | Ownership | Stores | Cleanup Mechanism | Failure Error |
|---|---|---|---|---|
| **JVM Stack** | **One per thread** | Stack frames (local primitives, local object references, operand stack, return address) | Automatic pop on method return ($O(1)$) | `StackOverflowError` |
| **Heap** | **Shared across threads** | All objects, arrays, and their instance fields | **Garbage Collector** | `OutOfMemoryError: Java heap space` |
| **Metaspace** | **Shared across threads** | Class metadata, method definitions, runtime constant pool | Native OS memory (class unloading when ClassLoader is GC'd) | `OutOfMemoryError: Metaspace` |

> **Accuracy Note:** Local primitive variables live in the thread's stack frame, while an object and its instance fields live on the Heap (though a JIT compiler may optimize away short-lived allocations via escape analysis).

---

## 3. JIT Compilation Basics

1. The JVM **Interpreter** begins executing bytecode immediately so startup stays fast.
2. Profiling counters track how frequently methods and loops run.
3. Once a method crosses a hotness threshold, the **JIT (Just-In-Time) Compiler** compiles it to optimized native machine code (performing **method inlining**, dead-code elimination, and loop optimizations).

---

## 🏆 Mastery Criteria

- [ ] Trace Loading $\rightarrow$ Linking (Verify/Prepare/Resolve) $\rightarrow$ Initialization (and explain why static blocks run during Initialization).
- [ ] Explain why each thread has its own Stack while sharing the Heap.
- [ ] Explain why JIT compilation improves throughput over pure interpretation.

---

**Next:** [02 — Garbage Collection, Reachability & Memory Errors](./02-garbage-collection-reachability-and-memory-errors.md)

