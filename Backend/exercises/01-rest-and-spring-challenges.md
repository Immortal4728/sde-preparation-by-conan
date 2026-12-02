# 🎯 Exercises 01–03 — Maven, Spring Core & REST APIs

> Solve before checking [Solutions](./solutions/01-rest-and-spring-solutions.md).

1. **Architecture Bug:** A teammate puts `private final OrderRepository repo` via `@Autowired` on the field (`@Autowired private OrderRepository repo;`), and also puts `private User currentUser;` inside a `@Service` class to share across methods. Spot **2 bugs** and fix both!
2. **Design Task:** Write the clean Java interfaces/classes (`OrderController`, `CreateOrderRequest` record with `@Valid`, `GlobalExceptionHandler`) for `POST /api/v1/orders` returning `201 Created` on success and structured `400` field errors on invalid input.
3. **Trace:** Why doesn't `@RestControllerAdvice` catch an expired JWT exception thrown inside your `JwtAuthFilter`?

