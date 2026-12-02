# 02 — `Optional`, `java.time` & `record`s

> Eliminate `NullPointerException` guesswork in return types (`Optional`), replace broken mutable `java.util.Date` code (`java.time`), and remove boilerplate from immutable DTOs (`record`).

---

## 1. `Optional<T>` (Explicitly Modeling "Might Be Absent")

Use `Optional<T>` as a **method return type** when a search/lookup might legitimately find nothing (avoid using `Optional` for fields or method parameters).

```java
Optional<User> userOpt = userRepo.findById(42);

// ✅ Safe extraction:
String name = userOpt.map(User::name).orElse("Guest");

// ⚠️ PERFORMANCE TRAP: `orElse(expr)` ALWAYS evaluates `expr`, even when `userOpt` IS present!
User u1 = userOpt.orElse(createDefaultInDb());         // ❌ Runs createDefaultInDb() every time!
User u2 = userOpt.orElseGet(() -> createDefaultInDb()); // ✅ LAZY! Only runs when empty!
```
Never call `.get()` blindly without `.isPresent()`—use `.orElse()`, `.orElseGet()`, or `.orElseThrow()`.

---

## 2. Modern Date & Time API (`java.time`)

Legacy `java.util.Date` was **mutable**, **not thread-safe**, and had 0-indexed months (`0 = January`)! Java 8's `java.time` classes are **immutable and thread-safe**:

| Class | Represents | Use For |
|---|---|---|
| **`LocalDate`** | Date only (`2026-12-02`) | Birthdays, holidays, invoice due dates |
| **`LocalTime`** | Time only (`14:30:00`) | Daily alarm / store opening hours |
| **`LocalDateTime`** | Date + time (no timezone) | Local wall-clock display without zone context |
| **`Instant` / `ZonedDateTime`** | UTC timestamp / timezone-aware datetime | **Database persistence, server logs, API timestamps!** |

---

## 3. Records (Java 16+) — Concise Immutable Data Carriers

```java
public record UserDto(long id, String email) {
    // Compact constructor for validation:
    public UserDto {
        if (email == null || !email.contains("@")) throw new IllegalArgumentException("Invalid email");
    }
}
```
One line automatically generates:
- `private final` fields (`id`, `email`) + `final` class (cannot be extended)
- Canonical constructor + accessor methods (`u.id()`, `u.email()`, no `get` prefix)
- Valid **`equals()`**, **`hashCode()`**, and **`toString()`**!

*Important Boundary:* Records provide **shallow immutability**—if a record contains a mutable `List<String>`, copy it (`List.copyOf(...)`) in the compact constructor!

---

## 🏆 Mastery Criteria

- [ ] Contrast `Optional.orElse(...)` vs `Optional.orElseGet(...)`.
- [ ] Explain why `Instant` / `ZonedDateTime` beats legacy `Date`, and why `LocalDate` has no timezone.
- [ ] Write a `record` with compact validation and explain what methods the compiler auto-generates.

---

**Next:** [Optional Topics & Quick References](../optional-topics/README.md)

