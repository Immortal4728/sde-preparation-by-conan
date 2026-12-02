# 🎯 Exercises 07 — Multithreading & Concurrency

> Solve before checking [Concurrency Solutions](./solutions/07-concurrency-solutions.md).

---

## Challenge 1 — Spotting the Hidden Race on `ConcurrentHashMap`
Why is this frequency counter **NOT thread-safe** even though `map` is a `ConcurrentHashMap`? Fix it in 1 line:
```java
ConcurrentHashMap<String, Integer> counts = new ConcurrentHashMap<>();
// Called concurrently by 20 threads:
void recordHit(String endpoint) {
    Integer cur = counts.get(endpoint);
    counts.put(endpoint, (cur == null ? 0 : cur) + 1);
}
```

## Challenge 2 — Blank-Editor Implementation: Alternating Odd/Even Printer
Write a Java program with **2 threads** (`OddThread` and `EvenThread`) that cooperate using `synchronized`, `wait()`, and `notifyAll()` to print `1 2 3 4 ... 20` strictly in order!

## Challenge 3 — Blank-Editor Implementation: Parallel Sum with `ExecutorService` + `Callable`
Split a large `int[]` array into 4 chunks, submit 4 `Callable<Long>` tasks to `Executors.newFixedThreadPool(4)`, sum the `Future<Long>` results, and shut down the executor cleanly.

