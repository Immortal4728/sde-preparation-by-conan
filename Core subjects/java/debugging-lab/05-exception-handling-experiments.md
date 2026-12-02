# 🧪 Debugging Lab 05 — Exception Handling Experiments

---

## Experiment 1: `finally` Return Override Trap
1. Write a method with `try { int x = 10 / 0; return 1; } catch (Exception e) { return 2; } finally { return 3; }`.
2. Predict and run—observe why `3` returns.
3. Now remove `return 3;` from `finally` (just print `"finally"`) and remove the `catch` block. Observe `"finally"` printing *before* `ArithmeticException` propagates to `main`!

## Experiment 2: Observing Suppressed Exceptions in `try-with-resources`
1. Write a tiny class `BrokenResource implements AutoCloseable` whose `use()` throws `IllegalStateException("Work failed")` and `close()` throws `IOException("Close failed")`.
2. Call `use()` inside `try (BrokenResource r = new BrokenResource()) { r.use(); }`.
3. Catch `Exception e`, print `e.getMessage()`, and iterate `e.getSuppressed()`—verify that `"Work failed"` is primary and `"Close failed"` is preserved as suppressed!

