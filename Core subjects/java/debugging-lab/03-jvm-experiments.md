# 🧪 Debugging Lab 03 — JVM & Memory Experiments

---

## Experiment 1: Observing Lazy Class Loading
1. Create class `Helper` with `static { System.out.println("Helper loaded!"); }` and `static final int CONST = 42;` plus `static int VAL = 10;`.
2. In `Main`, access `Helper.CONST` first—observe whether `"Helper loaded!"` prints! *(Compile-time constants get inlined without initializing the class!)*
3. Next, access `Helper.VAL` and watch `"Helper loaded!"` print once.

## Experiment 2: Triggering `StackOverflowError` & Measuring Max Depth
1. Write a recursive method `static void dive(int depth)` that prints/tracks `depth` and calls `dive(depth + 1)`.
2. Run it and observe the approximate stack depth before `StackOverflowError` hits.
3. Re-run with `java -Xss256k ...` vs `java -Xss2m ...` and see the maximum recursion depth change!

## Experiment 3: Triggering `OutOfMemoryError: Java heap space`
1. Create a `List<byte[]> leak = new ArrayList<>();` and in a loop allocate `new byte[1024 * 1024]` (`1 MB`) and add it to `leak`.
2. Run with a capped heap: `java -Xmx64m HeapLeakLab`.
3. Observe `OutOfMemoryError`—then modify the loop to **not** retain the `byte[]` inside `leak`, re-run with `-Xmx64m`, and watch it run indefinitely because GC reclaims dead arrays!

