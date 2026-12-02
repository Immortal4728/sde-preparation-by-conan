# 01 — Exception Hierarchy & Propagation

> Exceptions separate normal business flow from error handling—letting a deep helper method report a failure up the Call Stack without polluting every intermediate return type.

---

## 1. The `Throwable` Hierarchy

```text
                              java.lang.Object
                                     │
                                 Throwable
                                /         \
                            Error         Exception
                   (Serious JVM errors)    /       \
                   - OutOfMemoryError   Checked    RuntimeException (Unchecked)
                   - StackOverflowError  - IOException   - NullPointerException
                                         - SQLException  - IllegalArgumentException
                                                         - IndexOutOfBoundsException
```

### Checked vs. Unchecked vs. Error
| Category | Compiler Forces `try/catch` or `throws`? | Meaning & Intent |
|---|---|---|
| **`Error`** | No | Fatal JVM/environment failure (do not try to catch and recover!) |
| **Checked Exception** | **Yes** | Recoverable external failure caller can reasonably handle (missing file, socket timeout) |
| **Unchecked (`RuntimeException`)** | No | Programming bugs, bad arguments, or unrecoverable contract violations (`IllegalArgumentException`, `IllegalStateException`) |

---

## 2. `try`, `catch`, `finally` & `throw` vs. `throws`

- **`throw`:** Actively throws an exception object inside code (`throw new IllegalArgumentException("Negative amount");`).
- **`throws`:** Declares in a method signature that the caller must handle/propagate a checked exception (`void readFile() throws IOException`).

### Catch Block Ordering Rule
Always catch **most specific exception first**, broadest (`Exception`) last—otherwise compilation fails with `"exception has already been caught"`.

```java
try {
    loadConfig("app.conf");
} catch (FileNotFoundException e) {   // More specific subclass FIRST
    // fallback to default config
} catch (IOException e) {             // Parent class SECOND
    // log I/O failure
} finally {
    // Always runs (even if try/catch returns!) unless JVM exits (`System.exit`) or fatal crash
}
```

---

## 3. Exception Propagation (Stack Unwinding)

When an exception is thrown inside `methodC()`:
1. JVM checks if `methodC` has a matching `catch` block.
2. If not, `methodC`'s stack frame is **popped immediately** and the exception propagates to `methodB()`, then `methodA()`, then `main()`.
3. If `main()` doesn't catch it, the thread terminates and prints the full **Stack Trace**!

---

## 🏆 Mastery Criteria

- [ ] Contrast Checked vs Unchecked Exceptions vs `Error` with real examples.
- [ ] Explain `throw` vs `throws` and why catch blocks must order subclasses before superclasses.
- [ ] Trace how an unhandled exception unwinds Stack frames.

---

**Next:** [02 — `try-with-resources`, Custom Exceptions & Pitfalls](./02-try-with-resources-custom-exceptions-and-pitfalls.md)

