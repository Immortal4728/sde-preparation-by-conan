# 02 — Global Exception Handling & Request Interception Order

---

## 1. `@RestControllerAdvice` + `@ExceptionHandler`

Never wrap every Controller method in `try-catch`! Centralize error mapping in one global handler returning a consistent JSON structure (e.g., `ProblemDetail` or custom `ApiError(timestamp, status, message, fieldErrors)`):

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiError> handleNotFound(ResourceNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(new ApiError(404, ex.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class) // Triggered by @Valid failure!
    public ResponseEntity<Map<String, String>> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors()
          .forEach(err -> errors.put(err.getField(), err.getDefaultMessage()));
        return ResponseEntity.badRequest().body(errors);
    }
}
```
*(Never return raw stack traces or SQL error text to API clients—log the full stack trace server-side and return a clean generic message for 500s!)*

---

## 2. Exact Execution Order: Filter vs. Interceptor vs. ControllerAdvice

```text
Request ──► Servlet Filter ──► DispatcherServlet ──► HandlerInterceptor.preHandle()
                                                            │
                                                            ▼
                                                       Controller
                                                            │ (Exception thrown!)
                                                            ▼
                                                 @RestControllerAdvice
```
- Errors thrown **inside a Servlet Filter** (like JWT auth failure!) happen **before `DispatcherServlet`**, so `@RestControllerAdvice` does **NOT** catch them unless configured explicitly!

---

## 🏆 Mastery Criteria

- [ ] Build a `@RestControllerAdvice` handling custom domain exceptions and `@Valid` field errors cleanly.
- [ ] Explain why `@RestControllerAdvice` doesn't catch exceptions thrown inside Servlet Filters.

---

**Next:** [Module 04 — JPA, Hibernate & Transactions](../04-jpa-hibernate-and-transactions/README.md)

