# 🧪 Debugging Lab 01 — Fundamentals Experiments

> **Do not just read.** Open a blank `.java` file, type each experiment, predict the output **before** compiling, then run it and verify *why* your prediction matched or failed.

---

## Experiment 1: Observing Integer Overflow & Narrowing Wrap
1. Create `OverflowLab.java`.
2. Print `Integer.MAX_VALUE`, `Integer.MAX_VALUE + 1`, and `(byte) 130`.
3. Write a loop computing `mid = (low + high) / 2` with `low = 1_500_000_000` and `high = 2_000_000_000`. Observe the negative `mid` bug, then fix it with `low + (high - low) / 2`.

## Experiment 2: Observing Floating-Point Imprecision
1. Print `0.1 + 0.2` and `(0.1 + 0.2 == 0.3)`.
2. Loop `double total = 0.0; for (int i = 0; i < 10; i++) total += 0.1;` and print `total`.
3. Repeat using `BigDecimal("0.1")` vs `new BigDecimal(0.1)` (double constructor!). Notice why passing a `double` to `BigDecimal` still leaks binary error!

## Experiment 3: Proving Pass-by-Value Reference Copying
1. Write `swapArrays(int[] a, int[] b)` that reassigns `a = b; b = temp;` inside the method, then print `a[0]` and `b[0]` back in `main`.
2. Observe why `main`'s arrays did **not** swap—then mutate `a[0] = 999` inside the method and observe *that* change sticking.

## Experiment 4: Timing `String +=` vs. `StringBuilder`
1. Measure `System.nanoTime()` for appending `"x"` `50_000` times using `String +=` vs `StringBuilder.append()`.
2. Increase to `150_000` and observe how `String +=` grows ~9× slower ($3^2$) while `StringBuilder` grows ~3×!

## Experiment 5: String Pool Constant Folding vs. Runtime Concat
1. Predict `true` or `false` for all 4 lines, then compile and run:
   ```java
   String a = "conan";
   String b = "co" + "nan";
   String part = "co";
   String c = part + "nan";
   String d = new String("conan");
   System.out.println((a == b) + " " + (a == c) + " " + (a == d) + " " + (a == c.intern()));
   ```
2. Bonus: Run `javap -c` on your class and look at how `b` vs `c` were compiled!

