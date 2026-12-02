# 01 — Threads, Lifecycle & `Runnable` vs. `Callable`

> A Process has isolated memory; **Threads** inside a Java process share the **same Heap and Metaspace** while keeping private **Stacks**—enabling fast concurrent execution alongside shared-state bugs.

---

## 1. Thread Lifecycle (`Thread.State`)

```text
   new Thread() ──► [ NEW ] ──start()──► [ RUNNABLE ] ──(finishes/throws)──► [ TERMINATED ]
                                           ▲   │  │
                     monitor lock acquired │   │  │ wait() / join()
                     or sleep/I/O finished │   │  ▼
                                    [ BLOCKED ] [ WAITING / TIMED_WAITING ]
```

- **`NEW`:** Thread object created, not yet started.
- **`RUNNABLE`:** Ready to run or currently running on a CPU core (OS scheduler decides exact turn).
- **`BLOCKED`:** Waiting to acquire a `synchronized` monitor lock held by another thread.
- **`WAITING` / `TIMED_WAITING`:** Waiting on `wait()`, `join()`, or `sleep(ms)`.
- **`TERMINATED`:** Execution complete (a thread can **never** be `.start()`ed twice—throws `IllegalThreadStateException`!).

---

## 2. Creating Threads: `Runnable` vs. `Callable` (Prefer Over `extends Thread`)

- **Why implement `Runnable` instead of `extends Thread`?** Java only allows single class inheritance—`implements Runnable` separates **the task** from **the worker thread** and works cleanly with Thread Pools (`ExecutorService`).

| Feature | `Runnable` | `Callable<V>` |
|---|---|---|
| **Method** | `void run()` | `V call() throws Exception` |
| **Returns a Value?** | ❌ No | ✅ Yes (retrieved via `Future<V>`) |
| **Checked Exceptions?** | ❌ Cannot declare `throws` | ✅ Can throw checked exceptions |

---

## 3. `start()` vs. `run()` & Key Thread Methods

- **`t.start()`:** Allocates a **new call stack** and asks the OS/JVM to schedule `run()` concurrently on a separate thread.
- **`t.run()`:** **Just a normal method call on the caller's thread!** Zero concurrency happens!
- **`t.join()`:** Caller thread pauses until `t` finishes execution.
- **`Thread.sleep(ms)`:** Pauses current thread for `ms` **without releasing any held `synchronized` locks!** *(Whereas `obj.wait()` **releases** the monitor lock!)*.

---

## 🏆 Mastery Criteria

- [ ] Trace all 6 `Thread.State` transitions.
- [ ] Explain why calling `t.run()` directly runs sequentially on `main`.
- [ ] Contrast `Runnable` vs `Callable<V>` and `Thread.sleep()` vs `Object.wait()` lock behavior.

---

**Next:** [02 — Race Conditions, `synchronized`, Locks & `volatile`](./02-race-conditions-synchronized-locks-and-volatile.md)

