# 🔄 Process Management & Threads — Patterns & Fundamentals

> Understand the boundary between isolated **Processes** and shared-memory **Threads**—the foundation of concurrency, context switching, and backend server scaling.

---

## 📖 Essential Vocabulary (Read First!)

| Term | Meaning |
|------|---------|
| **Program vs Process** | Program = passive binary on disk; Process = active program in memory with its own address space |
| **Thread** | Lightweight unit of execution inside a process; shares **Heap/Code/Data**, owns private **Stack & Registers** |
| **PCB (Process Control Block)** | Kernel struct storing Process ID, State, Program Counter, Registers, Memory limits, Open files |
| **Context Switch** | Saving CPU state of Process/Thread A into its PCB/TCB and loading B's state |
| **OS Types** | **Batch** (grouped jobs, no interaction), **Time-Sharing** (CPU slices), **Real-Time** (strict deadlines), **Distributed** (networked nodes) |

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: Process vs Thread, PCB & States](./Pattern-01-Process-vs-Thread-PCB-and-States.md) | Memory sharing, context switch cost, 5/7-state lifecycle | *"What do threads share vs own, and why is switching processes slower than switching threads?"* |
| [Pattern 02: IPC, System Calls & Threading Models](./Pattern-02-IPC-System-Calls-and-Threading-Models.md) | Shared Memory vs Message Passing, `fork()`/`exec()`, Zombie/Orphan, User vs Kernel threads | *"How do processes talk, how does `fork()` work, and what kills/orphans a child process?"* |

