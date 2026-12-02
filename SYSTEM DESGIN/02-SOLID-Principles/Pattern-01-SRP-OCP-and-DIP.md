# Pattern 1: SRP, OCP & DIP

> The holy trinity of clean LLD architecture: split responsibilities (**SRP**), replace `if-else` switches with polymorphic extensions (**OCP**), and inject abstractions (**DIP**).

---

## 🔍 Beginner Audit: The "God-Service with `if-else`" Anti-Pattern

Look at a typical beginner `OrderProcessor`:
```java
class OrderProcessor {
    private MySQLOrderRepo repo = new MySQLOrderRepo(); // ❌ Violates DIP!
    void process(Order o, String payType) {             // ❌ Violates SRP + OCP!
        // 1. Validate & calculate tax
        // 2. if (payType.equals("UPI")) ... else if (payType.equals("CARD")) ...
        // 3. repo.save(o)
        // 4. Send email SMTP directly
    }
}
```
Why does this fail in real interviews? Adding `"CRYPTO"` or switching MySQL $\rightarrow$ Postgres forces you to edit and risk breaking `OrderProcessor`!

---

## Core Technical Intuition — How SRP + OCP + DIP Click Together

Core mental model:

> **"Give each class 1 job (SRP), define an interface at change boundaries (OCP), and inject the concrete implementation from outside (DIP)."**

```text
  [ CheckoutService ]  ──depends on──►  <<interface>> PaymentGateway   (DIP + OCP!)
     (SRP: orchestrates)                     ▲
                                    ┌────────┴────────┐
                              [ UpiGateway ]    [ CardGateway ]
```

---

## ☕ Standard Java Code Templates

### Refactoring to SRP + OCP + DIP
```java
// 1. Abstraction (DIP & OCP boundary)
public interface PaymentGateway {
    void pay(double amount);
}

// 2. Extensions (New payment methods require ZERO edits to CheckoutService!)
public class UpiGateway implements PaymentGateway {
    public void pay(double amount) { /* UPI logic */ }
}

public class CardGateway implements PaymentGateway {
    public void pay(double amount) { /* Card logic */ }
}

// 3. High-Level Module (SRP + Constructor Injection!)
public class CheckoutService {
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepo;

    public CheckoutService(PaymentGateway paymentGateway, OrderRepository orderRepo) {
        this.paymentGateway = paymentGateway; // Injected abstraction (DIP)
        this.orderRepo = orderRepo;
    }

    public void checkout(Order order) {
        paymentGateway.pay(order.getTotal());
        orderRepo.save(order);
    }
}
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Testing what happens when a PM says: *"Add Apple Pay AND support MongoDB in tests!"*

| Metric | Naive `OrderProcessor` | SRP + OCP + DIP `CheckoutService` |
|--------|------------------------|-------------------------------------|
| **Files modified to add Apple Pay** | Edit `OrderProcessor.java` (risk breaking UPI/Card!) | Add `ApplePayGateway.java` — **0 edits to `CheckoutService`**! |
| **Unit testing `checkout()` without a real DB** | Impossible (`new MySQLOrderRepo()` hardcoded!) | Pass a `MockOrderRepo` implementing `OrderRepository`! |

---

## 💡 Conceptual Depth Progression

```text
God Class + Hardcoded `new` + `if-else` Switching
        ↓
Extract Cohesive Classes (SRP)
        ↓
Extract Interfaces for Varying Behavior (OCP)
        ↓
Inject Dependencies via Constructor (DIP / DI)
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Warning | Why? |
|---------|------|
| **Over-splitting SRP into 50 micro-classes for 1-line getters** | "One reason to change" means **one actor/domain responsibility**, not "one method per class"! |
| **DIP vs Dependency Injection (DI)** | **DIP** is the *design principle* ("depend on interfaces"); **DI** (passing via constructor / Spring `@Autowired`) is the *technique* used to achieve DIP! |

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

1. **Foundation:** Define **SRP**, **OCP**, and **DIP** in one sharp sentence each without textbook fluff.
2. **Core:** Refactor an `InvoiceService` that calculates totals, prints HTML, and saves to Postgres into clean SRP + DIP classes.
3. **Core:** Explain the difference between **DIP** (Principle), **IoC** (Inversion of Control), and **DI** (Dependency Injection).
4. **Core:** In Parking Lot LLD, where does **OCP** appear directly? *(Pricing rules: Hourly, Flat, Weekend!)*
5. **Interview Hidden:** Your teammate writes `if (vehicle instanceof Bike) rate = 10; else if (vehicle instanceof Car) rate = 20;` inside `ParkingLot.exit()`. Which SOLID principle is broken, and how do you fix it?
6. **Interview Hidden:** Why is **Constructor Injection** preferred over Field Injection (`@Autowired private Repo repo;`) for DIP & testing? *(Guarantees non-null required dependencies, immutability via `final`, and effortless unit testing with `new Service(mockRepo)`).*

---

## 🏆 Mastery Criteria

- [ ] Spot `if-else` / `instanceof` type checks and refactor them immediately with OCP + interfaces.
- [ ] Explain DIP vs DI clearly and always inject dependencies through constructors.

---

## ➡️ Next Step

Move to **[Pattern 02: LSP & ISP](./Pattern-02-LSP-and-ISP.md)**!

