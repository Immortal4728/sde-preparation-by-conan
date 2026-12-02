# ✅ Solutions — 01–03 REST & Spring Core

1. **Bug 1:** Mutable `currentUser` field in a Singleton `@Service` causes cross-user race conditions! Pass `userId` as a method parameter (or read from thread-scoped `SecurityContextHolder`). **Bug 2:** Field injection hides dependencies; switch to Constructor Injection (`private final OrderRepository repo;`).
2. Use `@RestController`, `record CreateOrderRequest(@NotNull Long userId, @Positive int qty) {}`, `@Valid @RequestBody`, `ResponseEntity.status(HttpStatus.CREATED)`, and `@RestControllerAdvice` handling `MethodArgumentNotValidException`.
3. `JwtAuthFilter` runs in the **Servlet Filter chain BEFORE `DispatcherServlet`**, whereas `@RestControllerAdvice` only intercepts exceptions thrown inside MVC Controllers (`DispatcherServlet` scope). Write error JSON directly to `HttpServletResponse` (or use `AuthenticationEntryPoint` / `HandlerExceptionResolver`).

