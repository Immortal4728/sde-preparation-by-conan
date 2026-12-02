# 🧪 Debugging Lab 07 — Concurrency Experiments

---

## Experiment 1: Exposing a Real Race Condition (`count++`)
1. Create a shared `static int count = 0;` (even mark it `volatile`!).
2. Spawn 10 threads using `Thread` or `ExecutorService`, each incrementing `count++` `10_000` times. `join()` all threads.
3. Run 5 times—observe values like `87,412` instead of `100,000`, proving `volatile` does **not** solve read-modify-write atomicity!
4. Replace `int` with `AtomicInteger` (`incrementAndGet()`) and observe `100,000` every time.

## Experiment 2: Observing `run()` vs. `start()`
Print `Thread.currentThread().getName()` inside a `Runnable`, then call `t.run()` vs `t.start()`. Observe `"main"` vs `"Thread-0"`.

## Experiment 3: Triggering & Fixing a Deadlock
1. Create `Object lock1 = new Object(), lock2 = new Object();`.
2. Thread A acquires `lock1`, `sleep(50)`, then tries `lock2`. Thread B acquires `lock2`, `sleep(50)`, then tries `lock1`.
3. Run and watch the program hang permanently (Deadlock!). Fix by ordering both threads to lock `lock1` then `lock2`.

