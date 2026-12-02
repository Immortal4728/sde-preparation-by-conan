# 🧪 Debugging Lab 02 — OOP Experiments

> Write, predict, compile, and observe each behavior directly.

---

## Experiment 1: Static + Instance + Constructor Initialization Order
Create `Parent` and `Child` classes, each containing:
- a `static { ... }` block
- an instance `{ ... }` block
- a constructor printing a message

In `main`, call `new Child();` **twice**. Observe:
1. Which `static` block runs first (`Parent` or `Child`)?
2. Why do `static` blocks run only **once** while instance blocks and constructors run on **every** `new`?

## Experiment 2: Calling a `static` Method on a `null` Reference
1. Declare `User u = null;` where `User` has `static void ping()`.
2. Call `u.ping();` and observe why it runs without `NullPointerException`.
3. Now call an instance method `u.instancePing();` and observe the NPE.

## Experiment 3: Field Shadowing vs. Runtime Overriding
1. Create `Parent p = new Child();` where both declare `int x` (`10` vs `20`) and `void show()`.
2. Print `p.x` and call `p.show()`.
3. Cast `((Child) p).x` and verify why fields resolve by **reference type** while overridden methods resolve by **runtime object**.

## Experiment 4: Removing the Default Constructor
1. Create `Box(int size)` with no zero-arg constructor.
2. Create `ColorBox extends Box` with an empty constructor `ColorBox() {}`.
3. Compile and read the exact `javac` error message explaining why implicit `super()` failed.

