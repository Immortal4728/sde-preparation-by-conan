# 🌐 Module 03: REST APIs, Validation & Error Handling

> Design clean, predictable HTTP APIs using **DTOs** (never leaking DB Entities!), **Bean Validation**, **Pagination**, and **Global Exception Handling (`@RestControllerAdvice`)**.

---

## 🗺️ Module Structure

| Document | Focus | Key Question |
|---|---|---|
| [01 — REST Controllers, DTOs, Validation & Pagination](./01-rest-controllers-dtos-and-validation.md) | `@RestController`, DTO vs Entity, `@Valid`, `ResponseEntity`, `Pageable`, Idempotency | *"Why should a Controller NEVER accept or return a JPA `@Entity` directly?"* |
| [02 — Global Error Handling & Filters](./02-global-exception-handling-and-filters.md) | `@RestControllerAdvice`, `@ExceptionHandler`, uniform errors, Filter vs Interceptor vs AOP | *"How do you turn random exceptions into clean 400/404/409 JSON payloads globally?"* |

