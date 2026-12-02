# 🧵 Module 07: Multithreading & Concurrency (High Priority)

> Understand how threads share Heap memory while running independently on CPU cores—why unsynchronized `count++` loses updates, how `synchronized`, `Lock`, `volatile`, and `AtomicInteger` fix it, and how `ExecutorService` manages thread pools safely.

---

## 🗺️ Module Structure

| Document | Core Focus | Key Question Answered |
|---|---|---|
| [01 — Threads, Lifecycle & `Runnable` vs `Callable`](./01-threads-lifecycle-and-runnable-vs-callable.md) | Process vs Thread, `NEW/RUNNABLE/BLOCKED/WAITING/TIMED_WAITING/TERMINATED`, `start()` vs `run()`, `join()` | *"Why does calling `t.run()` run on the main thread instead of starting a new thread?"* |
| [02 — Race Conditions, `synchronized`, Locks & `volatile`](./02-race-conditions-synchronized-locks-and-volatile.md) | Atomicity vs Visibility, Critical Sections, `synchronized`, `ReentrantLock`, `volatile` | *"Why doesn't `volatile` make `count++` thread-safe?"* |
| [03 — Deadlocks, `wait`/`notify`, Executors & Atomics](./03-deadlocks-wait-notify-executors-and-atomics.md) | Deadlocks, Producer-Consumer (`wait`/`notify` vs `BlockingQueue`), `ExecutorService`, `Future`, `ConcurrentHashMap`, `AtomicInteger` | *"How do you avoid creating a new `Thread` per request in a backend server?"* |

---

## 🧪 Hands-On Practice

- **Debugging Experiments:** [Debugging Lab 07 — Concurrency Experiments](../debugging-lab/07-concurrency-experiments.md)
- **Blank-Editor Challenges:** [Exercises 07 — Concurrency Challenges](../exercises/07-concurrency-challenges.md)

---

## 🏆 Module Mastery Checklist

- [ ] Contrast `Runnable` vs `Callable` and explain `start()` vs `run()` (`Thread.currentThread()`).
- [ ] Explain why `count++` fails across threads and contrast `volatile` (visibility) vs `synchronized`/`AtomicInteger` (atomicity + visibility).
- [ ] Reproduce and fix a Deadlock using deterministic lock ordering.
- [ ] Replace raw `new Thread()` usage with `ExecutorService`, `ConcurrentHashMap`, and `BlockingQueue`.

