# ✅ Solutions & Reasoning — 07 Concurrency

---

## Challenge 1
- **Why it races:** `get()` and `put()` are individually thread-safe, **but the read-increment-write sequence across the two calls is NOT atomic!** Two threads can both `get("login") == 5` and both `put("login", 6)`.
- **1-Line Atomic Fix:** `counts.merge(endpoint, 1, Integer::sum);` (or store `AtomicInteger` via `computeIfAbsent`).

## Challenge 2 — Ordered Odd/Even Printer
```java
class Printer {
    private int num = 1;
    private final int max;
    Printer(int max) { this.max = max; }

    synchronized void printOdd() throws InterruptedException {
        while (num <= max) {
            while (num % 2 == 0) wait();
            if (num <= max) System.out.print(num++ + " ");
            notifyAll();
        }
    }

    synchronized void printEven() throws InterruptedException {
        while (num <= max) {
            while (num % 2 != 0) wait();
            if (num <= max) System.out.print(num++ + " ");
            notifyAll();
        }
    }
}
```

## Challenge 3 — Parallel Sum (`ExecutorService`)
```java
ExecutorService pool = Executors.newFixedThreadPool(4);
List<Future<Long>> futures = new ArrayList<>();
int chunk = (arr.length + 3) / 4;
for (int i = 0; i < arr.length; i += chunk) {
    int start = i, end = Math.min(arr.length, i + chunk);
    futures.add(pool.submit(() -> {
        long s = 0;
        for (int j = start; j < end; j++) s += arr[j];
        return s;
    }));
}
long total = 0;
for (Future<Long> f : futures) total += f.get();
pool.shutdown();
```

