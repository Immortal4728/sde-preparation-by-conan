# Pattern 1: Encapsulation, Contracts & Immutability

> Protect business invariants inside objects and program strictly against **Interfaces** so implementations can swap without rewriting callers.

---

## 🔍 Beginner Audit: Public Fields vs. Encapsulated Contracts

Suppose you model a `BankAccount` or `ParkingSpot` in an LLD round:

- ❌ **Naive Design (Anemic Public Data):**
  ```java
  class ParkingSpot {
      public boolean isOccupied; // Anyone anywhere can flip this without creating a Ticket!
  }
  ```
- ✅ **Encapsulated Contract:** State transitions happen **only** through explicit domain methods that validate preconditions (`assignVehicle()`, `vacate()`)!

---

## Core Technical Intuition — Designing Safe Boundaries

Core mental model:

> **"Hide mutable state inside the class (`private`), validate every state transition, and expose behavior through Interfaces so callers never care *how* it runs."**

```text
Caller (OrderService) ──depends only on──► <<interface>> PaymentProcessor
                                                    ▲
                                    ┌───────────────┴───────────────┐
                            [ UpiProcessor ]                [ CardProcessor ]
```

### Abstract Class vs. Interface (The LLD Decision Rule)
- **Use `interface`** when defining a **capability or swappable behavior** (`PricingStrategy`, `NotificationChannel`, `Searchable`). Multiple classes from unrelated hierarchies can implement it!
- **Use `abstract class`** when sharing **common fields/state, constructors, or skeleton template logic** across closely related classes (`AbstractVehicle` holding `licensePlate` & `VehicleType`).

---

## ☕ Standard Java LLD Templates

### 1. Enforcing Invariants via Domain Methods (Instead of Blind Setters)
```java
public class BankAccount {
    private final String accountId;
    private double balance; // Never expose setBalance()!

    public BankAccount(String accountId, double initialDeposit) {
        if (initialDeposit < 0) throw new IllegalArgumentException("Negative deposit");
        this.accountId = accountId;
        this.balance = initialDeposit;
    }

    public synchronized void withdraw(double amount) {
        if (amount <= 0 || amount > balance) {
            throw new IllegalStateException("Insufficient or invalid amount");
        }
        this.balance -= amount;
    }
}
```

### 2. Immutable Value Object (Thread-Safe by Default!)
```java
public final class Money {
    private final long amountInCents;
    private final String currency;

    public Money(long amountInCents, String currency) {
        this.amountInCents = amountInCents;
        this.currency = currency;
    }

    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) throw new IllegalArgumentException("Currency mismatch");
        return new Money(this.amountInCents + other.amountInCents, this.currency);
    }
}
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Auditing a Parking Spot booking without vs. with encapsulation when 2 threads call `park()`:

| Approach | Thread 1 | Thread 2 | Result |
|----------|----------|----------|--------|
| **Public field `spot.isOccupied = true`** | Checks `if (!spot.isOccupied)` (`false`) | Checks `if (!spot.isOccupied)` (`false`) | 💥 **Both park in 1 spot!** |
| **`synchronized boolean tryAssign(Vehicle v)`** | Acquires lock, sees free, sets `occupied = true`, returns `true` | Waits, acquires lock, sees `occupied == true`, returns `false` | ✅ **Invariant protected!** |

---

## 💡 Conceptual Depth Progression

```text
Public Fields & Blind Getters/Setters (Anemic Model)
        ↓
Private Fields + Validation inside Domain Methods
        ↓
Program to an Interface (Decoupling Callers)
        ↓
Abstract Class (Shared State) vs Interface (Swappable Capability)
        ↓
Immutable Value Objects (Zero Concurrency Risk)
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Anti-Pattern / Trap | Correct Choice | Why? |
|---------------------|----------------|------|
| **Generating `getX()` / `setX()` for every field automatically** | **Only expose meaningful domain transitions** (`spot.vacate()`, not `spot.setOccupied(false)`) | Blind setters bypass validation and leak internal state rules across the codebase. |
| **Using `double` for Money in LLD** | **`long` cents or `BigDecimal` inside a `Money` Value Object** | `0.1 + 0.2 != 0.3` in floating-point binary! |

---

## 📊 Difficulty Distribution

| Depth Tier | Count |
|------------|-------|
| **Foundation** | 2 |
| **Core** | 3 |
| **Interview Recognition** | 2 |
| **Total** | **7** |

---

## 🎯 Question Progression

1. **Foundation:** Why is having `setBalance(double)` on a `BankAccount` a design smell compared to `deposit()` / `withdraw()`?
2. **Foundation:** When should an LLD entity use an `abstract class` vs an `interface`?
3. **Core:** Design an immutable `OrderSnapshot` class containing a `List<OrderItem>` so callers cannot mutate the list via getter or original input reference (`List.copyOf()`!).
4. **Core:** Contrast **High Cohesion / Low Coupling** using an e-commerce `CheckoutService` example.
5. **Core:** Why do senior LLD designs wrap `(amount, currency)` in an immutable `Money` Value Object?
6. **Interview Hidden:** In a Ticket Booking LLD, you made `Seat.status` `public` and updated it directly from `BookingController` AND `CleanupCron`. Now double-bookings keep happening. Fix the class boundary.
7. **Interview Hidden:** Why does `Collections.unmodifiableList()` differ from `List.copyOf()` when building an immutable class? *(Hint: `unmodifiableList` is a live view—if the caller still holds the original list reference and `.add()`s to it, your "immutable" object mutates!)*.

---

## 🏆 Mastery Criteria

- [ ] Avoid blind setters; encapsulate state transitions with invariant checks.
- [ ] Decide between `interface` and `abstract class` cleanly in under 5 seconds.
- [ ] Build thread-safe Immutable Value Objects with defensive copying.

---

## ➡️ Next Step

Move to **[Pattern 02: Composition Over Inheritance & Relationships](./Pattern-02-Composition-Over-Inheritance-and-Relationships.md)**!

