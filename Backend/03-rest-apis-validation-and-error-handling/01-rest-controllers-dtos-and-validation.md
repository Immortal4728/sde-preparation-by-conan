# 01 — REST Controllers, DTOs, Validation & Pagination

---

## 1. Why DTOs Beat Exposing JPA `@Entity` Directly

- **Security Leak:** Returning `User` Entity directly risks leaking `passwordHash` or internal DB fields (and letting callers overwrite `role = "ADMIN"` via Mass Assignment on `@RequestBody User`!).
- **Lazy-Loading Crash / Infinite JSON Loop:** Serializing a `@Entity` triggers `LazyInitializationException` outside transactions or infinite recursion on bidirectional `@OneToMany`/`@ManyToOne`!
- **Contract Stability:** Use **Java `record` DTOs** (`CreateOrderRequest`, `OrderResponse`) so your API JSON doesn't break every time a DB column renames!

---

## 2. Clean Controller Patterns (`@Valid`, `ResponseEntity`, `Pageable`)

```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {
    private final OrderService service;
    public OrderController(OrderService service) { this.service = service; }

    @PostMapping
    public ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderReq req) {
        OrderResponse res = service.create(req);
        return ResponseEntity.status(HttpStatus.CREATED).body(res); // 201 Created!
    }

    @GetMapping("/{id}")
    public OrderResponse getById(@PathVariable Long id) {
        return service.findById(id);
    }

    @GetMapping
    public Page<OrderResponse> list(@RequestParam(required = false) String status, Pageable pageable) {
        return service.list(status, pageable); // ?page=0&size=20&sort=createdAt,desc
    }
}
```
- **`@PathVariable` vs `@RequestParam`:** Resource identifier (`/orders/{id}`) $\rightarrow$ `@PathVariable`; optional filtering/sorting/pagination (`?status=PAID&page=0`) $\rightarrow$ `@RequestParam` / `Pageable`.
- **Bean Validation (`jakarta.validation`):** `@NotBlank`, `@Email`, `@Positive`, `@Size`, `@Min`/`@Max` checked automatically when `@Valid` is present (returns `400 Bad Request` on failure!).

---

## 🏆 Mastery Criteria

- [ ] Give 3 concrete engineering reasons why Entities should not be exposed in Controller APIs.
- [ ] Pick proper HTTP status codes (`200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `429`) and explain `Pageable`.

---

**Next:** [02 — Global Error Handling & Filters](./02-global-exception-handling-and-filters.md)

