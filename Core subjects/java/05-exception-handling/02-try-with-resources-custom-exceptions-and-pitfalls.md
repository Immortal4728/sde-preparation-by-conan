# 02 — `try-with-resources`, Custom Exceptions & Common Pitfalls

> Real backend bugs happen when resources leak in `catch` blocks, when `finally` masks the real root exception, or when developers write empty `catch (Exception e) {}` blocks.

---

## 1. Resource Management: `try-with-resources`

Before Java 7, closing a file or DB connection inside `finally` was verbose and could **hide the original exception** if `.close()` itself threw an exception!

```java
// ✅ Clean, leak-proof `try-with-resources` (works for any `AutoCloseable`)
public List<String> readLines(Path path) throws IOException {
    try (BufferedReader reader = Files.newBufferedReader(path)) {
        return reader.lines().toList();
    } // `reader.close()` is guaranteed to run automatically, even on exception!
}
```
- **Multiple resources:** `try (Connection conn = ...; PreparedStatement ps = ...)` closes resources in **reverse order of declaration** (`ps` first, then `conn`).
- **Suppressed Exceptions:** If the `try` block throws `Ex1` AND `.close()` throws `Ex2`, `try-with-resources` throws **`Ex1`** (preserving the real root cause!) and attaches `Ex2` to `Ex1.getSuppressed()`.

---

## 2. Custom Domain Exceptions

In real services (and LLD interviews), create meaningful domain exceptions preserving the root cause (`cause` chaining):

```java
public class InsufficientBalanceException extends RuntimeException {
    private final double shortfall;

    public InsufficientBalanceException(String message, double shortfall) {
        super(message);
        this.shortfall = shortfall;
    }

    public InsufficientBalanceException(String message, Throwable cause, double shortfall) {
        super(message, cause); // Always preserve original stack trace when wrapping!
        this.shortfall = shortfall;
    }

    public double getShortfall() { return shortfall; }
}
```

---

## 3. Common Exception-Handling Mistakes (Interview Gold)

1. **Swallowing exceptions (`catch (Exception e) {}`):** Silently hides failures, making production debugging impossible. Always log with full context or rethrow wrapped in a domain exception.
2. **Returning inside `finally`:**
   ```java
   int test() {
       try { return 1 / 0; }      // Throws ArithmeticException!
       finally { return 42; }     // ❌ SILENTLY DISCARDS the exception and returns 42!
   }
   ```
   **Rule:** Never put `return` or `throw` inside `finally`.
3. **Catching broad `Throwable` or `Error`:** Catching `Throwable` accidentally catches `OutOfMemoryError` and hides fatal JVM failure.
4. **Using exceptions for normal control flow:** Don't loop until `ArrayIndexOutOfBoundsException`—creating an exception builds a full stack trace, which is slow.
5. **Dropping the `cause` when rethrowing:** Writing `throw new ServiceException(e.getMessage())` instead of `throw new ServiceException("...", e)` destroys the original line number and stack trace!

---

## 🏆 Mastery Criteria

- [ ] Explain why `try-with-resources` beats manual `finally { close(); }` (reverse closing + suppressed exceptions).
- [ ] Explain why `return` inside `finally` is dangerous.
- [ ] Write a custom exception preserving `Throwable cause`.

---

**Next:** [Module 06 — Java Collections Framework](../06-collections/README.md)

