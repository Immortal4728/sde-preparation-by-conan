# 🧪 Debugging Lab 09 — Modern Java Experiments

---

## Experiment 1: Proving Stream Lazy Evaluation & Short-Circuiting
1. Run:
   ```java
   List.of(1, 2, 3, 4, 5).stream()
       .filter(n -> { System.out.print("F" + n + " "); return n % 2 == 0; })
       .map(n -> { System.out.print("M" + n + " "); return n * 10; });
   ```
   Observe **zero output** because no terminal operation exists!
2. Now add `.findFirst()` and watch it print `F1 F2 M2 ` and stop immediately without inspecting `3, 4, 5`.

## Experiment 2: Observing `Optional.orElse` vs. `orElseGet`
1. Write `static String slowDefault() { System.out.println("EXPENSIVE!"); return "default"; }`.
2. Call `Optional.of("real").orElse(slowDefault());` — observe `"EXPENSIVE!"` STILL prints even though the Optional was non-empty!
3. Switch to `.orElseGet(() -> slowDefault())` and verify nothing prints.

