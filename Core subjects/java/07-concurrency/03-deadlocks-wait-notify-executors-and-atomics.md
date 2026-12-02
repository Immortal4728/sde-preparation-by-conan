# 03 — Deadlocks, `wait`/`notify`, `ExecutorService` & Concurrent Collections

> Production Java code rarely creates raw `new Thread()` instances or writes `wait()/notify()` by hand—it uses **`ExecutorService` thread pools, `BlockingQueue`, `ConcurrentHashMap`, and `Atomic*` variables**, while protecting against Deadlocks.

---

## 1. Deadlocks (And How to Eliminate Them)

```text
Thread 1: synchronized(LockA) { ... waiting for LockB ... }
Thread 2: synchronized(LockB) { ... waiting for LockA ... }   <-- Permanent freeze!
```
All 4 Coffman conditions hold—easiest to break in Java: **Canonical Lock Ordering** (always acquire `LockA` before `LockB`, e.g., by sorting account IDs `minId` first) or using `ReentrantLock.tryLock(timeout)`.

---

## 2. Inter-Thread Communication (`wait()` / `notifyAll()`)

Used inside a `synchronized (lock)` block (calling outside throws `IllegalMonitorStateException`):
- **`lock.wait()`:** Releases `lock` and sleeps until another thread calls `notify()` / `notifyAll()`.
- **Mandatory `while` Rule:** **Always wait inside a `while (!condition)` loop, never `if (!condition)`!** Spurious wakeups or another thread consuming the item first can wake a thread when the condition is still false.
- *(Modern Practical Alternative: **`BlockingQueue<T>`** like `ArrayBlockingQueue` handles Producer-Consumer locking and waiting automatically!)*

---

## 3. `ExecutorService`, `Future` & Thread Pools

Creating OS threads per request wastes memory and CPU context switching. **`ExecutorService`** reuses a fixed pool of worker threads:

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
Future<Integer> future = pool.submit(() -> 21 * 2); // Callable returning value
Integer result = future.get();                      // Blocks until ready
pool.shutdown();                                    // Always shut down pools cleanly!
```

---

## 4. Concurrent Collections & Atomic Variables

- **`ConcurrentHashMap<K, V>`:** Thread-safe replacement for `HashMap` / `Collections.synchronizedMap`. Uses **bucket-level synchronization + CAS** (lock-free reads!) instead of locking the whole map. *(Does **NOT** allow `null` keys or `null` values!).*
  - **Compound Action Trap:** `if (!map.containsKey(k)) map.put(k, v);` is STILL a race condition! Use atomic **`map.putIfAbsent(k, v)`** or **`map.computeIfAbsent(k, ...)`**.
- **`CopyOnWriteArrayList<T>`:** Creates a fresh array copy on every write so reads/iterations never lock or throw `ConcurrentModificationException` (great for rarely modified event listener lists!).
- **`AtomicInteger` / `AtomicLong`:** Lock-free thread-safe counters using CPU **CAS (Compare-And-Swap)** (`count.incrementAndGet()`).

---

## 🏆 Mastery Criteria

- [ ] Explain why `while` (not `if`) is mandatory around `wait()`, and why `BlockingQueue` is preferred.
- [ ] Explain why `ConcurrentHashMap` still races on `get()` + `put()` unless `computeIfAbsent` / `merge` is used.
- [ ] Contrast `ExecutorService` thread pools vs `new Thread()` per task and explain `AtomicInteger` (CAS).

---

**Next:** [Module 08 — Java I/O Fundamentals](../08-io/README.md)

