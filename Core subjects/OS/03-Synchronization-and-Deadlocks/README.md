# 🔐 Synchronization & Deadlocks — Patterns & Fundamentals

> When multiple threads touch shared memory simultaneously, execution order becomes unpredictable. Master locks, semaphores, classical sync problems, and deadlock prevention.

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: Critical Section, Mutex, Semaphore & Monitors](./Pattern-01-Critical-Section-Mutex-Semaphore-and-Monitors.md) | 3 CS criteria, Mutex vs Semaphore, Producer-Consumer, Readers-Writers, Dining Philosophers | *"How do I protect shared state without spinning forever or starving writers?"* |
| [Pattern 02: Deadlocks, Banker's Algorithm & Starvation](./Pattern-02-Deadlocks-Bankers-Algorithm-and-Starvation.md) | 4 Coffman conditions, Prevention, Banker's safety check, Detection & Recovery | *"What 4 conditions must ALL hold for a deadlock, and how do we break them?"* |

