# 🎯 Exercises 03 — JVM & Memory Fundamentals

> Solve before checking [JVM Solutions](./solutions/03-jvm-solutions.md).

---

## Challenge 1 — Reachability Trace
Trace which objects (`A`, `B`, `C`) are eligible for Garbage Collection right before `main` exits, at line `// POINT X`:
```java
class Node { Node next; }

public class GcTrace {
    public static void main(String[] args) {
        Node a = new Node(); // Obj1
        Node b = new Node(); // Obj2
        Node c = new Node(); // Obj3

        a.next = b;
        b.next = a; // Cycle between Obj1 and Obj2
        c.next = b;

        a = null;
        b = null;
        // POINT X
    }
}
```

## Challenge 2 — Diagnosing Production Failures
Diagnose the likely cause (`StackOverflowError` vs `OutOfMemoryError` vs neither) for each scenario:
1. A developer implements `toString()` on `Department` (which prints `employees`) and `toString()` on `Employee` (which prints `department`). Calling `System.out.println(dept)` crashes. Why?
2. A microservice caches every search query result in `private static final Map<String, byte[]> CACHE = new HashMap<>();` with no eviction limit. After 4 days in production, it crashes. Why?

## Challenge 3 — `Object` Eligibility Experiment
Write a short program using two local variables inside a helper method `createObjects()`, return to `main`, and explain **when** each allocated object becomes eligible for GC—without running `System.gc()`.

