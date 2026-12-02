# ⚠️ Module 05: Exception Handling

> Handle failures cleanly instead of swallowing stack traces or returning magic `-1` error codes—mastering Java's `Throwable` hierarchy, propagation, `try-with-resources`, and real-world exception pitfalls.

---

## 🗺️ Module Structure

| Document | Focus | Key Question Answered |
|---|---|---|
| [01 — Exception Hierarchy & Propagation](./01-exception-hierarchy-and-propagation.md) | `Error` vs `Exception` vs `RuntimeException`, `try/catch/finally`, `throw` vs `throws`, stack unwinding | *"When do you recover with a Checked Exception vs fail fast with an Unchecked Exception?"* |
| [02 — `try-with-resources`, Custom Exceptions & Pitfalls](./02-try-with-resources-custom-exceptions-and-pitfalls.md) | `AutoCloseable`, suppressed exceptions, custom domain exceptions, anti-patterns | *"Why can `return` inside `finally` silently swallow an active exception?"* |

---

## 🧪 Hands-On Practice

- **Debugging Experiments:** [Debugging Lab 05 — Exception Handling](../debugging-lab/05-exception-handling-experiments.md)
- **Blank-Editor Challenges:** [Exercises 05 — Exception Handling](../exercises/05-exception-handling-challenges.md)

---

## 🏆 Module Mastery Checklist

- [ ] Draw the `Throwable` hierarchy and distinguish `Error`, Checked `Exception`, and Unchecked `RuntimeException`.
- [ ] Trace exact execution flow across `try`, `catch`, `finally` (including `return` overrides and stack propagation).
- [ ] Write custom domain exceptions and safe resource cleanup using `try-with-resources`.

