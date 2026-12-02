# 02 — Race Conditions, `synchronized`, Locks & `volatile`

> A single line of Java like `count++` is **NOT atomic**—it is three separate CPU operations (**Read $\rightarrow$ Increment $\rightarrow$ Write**). Without proper synchronization or memory visibility, concurrent threads silently lose updates and read stale CPU-cached values.

---

## 1. Race Conditions & Critical Sections

```text
Initial: count = 0

Thread 1: reads count (0) ──► adds 1 (1) ──────────────────────► writes 1
Thread 2:       reads count (0) ──► adds 1 (1) ──► writes 1

Expected: 2   |   Actual: 1 (Lost Update!)
```
- **Race Condition:** Output depends on unpredictable thread scheduling timing.
- **Critical Section:** Code block accessing shared mutable state that must run under **Mutual Exclusion** (at most 1 thread at a time).

---

## 2. `synchronized` vs. `ReentrantLock`

### `synchronized` (Intrinsic Monitor Lock)
Every Java object has an intrinsic monitor lock:
- **Instance method `synchronized void inc()`:** Locks on **`this`**.
- **Static method `synchronized static void inc()`:** Locks on **`ClassName.class`**.
- **Block `synchronized (lockObj) { ... }`:** Locks only the minimal critical section (better throughput than locking an entire method!).
- Automatically releases lock on normal exit OR exception.

### `ReentrantLock` (`java.util.concurrent.locks`)
Explicit lock offering capabilities `synchronized` lacks:
- **`tryLock(timeout)`:** Avoid infinite blocking/deadlocks!
- **Fairness mode:** `new ReentrantLock(true)` grants locks roughly FIFO.
- **Interruptible waiting:** `lockInterruptibly()`.
- **Mandatory Rule:** **ALWAYS** unlock inside `finally { lock.unlock(); }` so exceptions never permanently leak the lock!

---

## 3. `volatile` — Visibility Without Mutual Exclusion

Modern CPUs cache variables in thread-local L1/L2 caches/registers. Thread A setting `boolean running = false;` might stay invisible to Thread B's `while (running)` loop!

- **`volatile`** guarantees **Visibility & Happens-Before ordering**: every write flushes directly to main memory, and every read fetches the latest value (and prevents compiler/CPU instruction reordering, e.g., Double-Checked Locking Singleton).
- **The Classic Interview Trap:** **`volatile` does NOT make `count++` thread-safe!** Two threads can still read `5` simultaneously from main memory and both write `6`! Use `synchronized` or `AtomicInteger` for compound read-modify-write operations.

| Requirement | Tool |
|---|---|
| **Simple flag written by 1 thread, read by many (`volatile boolean stop`)** | `volatile` |
| **Atomic single-variable counter/CAS (`count++`)** | `AtomicInteger` / `AtomicLong` |
| **Multi-statement invariant (`check balance -> deduct -> log`)** | `synchronized` or `ReentrantLock` |

---

## 🏆 Mastery Criteria

- [ ] Trace the exact Read-Modify-Write interleaving that breaks `count++`.
- [ ] Explain the difference between **`volatile`** (visibility/ordering) and **`synchronized`** (atomicity + visibility).
- [ ] Explain why `lock.unlock()` must always sit inside `finally`.

---

**Next:** [03 — Deadlocks, `wait`/`notify`, Executors & Atomics](./03-deadlocks-wait-notify-executors-and-atomics.md)

