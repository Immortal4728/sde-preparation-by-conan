# Pattern 2: LSP & ISP

> Stop creating inheritance traps that throw `UnsupportedOperationException` (**LSP**) and stop forcing classes to implement dummy methods from bloated interfaces (**ISP**).

---

## 🔍 Beginner Audit: Two Classic Broken Designs

1. **LSP Violation:** `ReadOnlyDocument extends Document`, where `Document.save()` works normally, **but** `ReadOnlyDocument.save()` throws `UnsupportedOperationException`! Any loop calling `doc.save()` crashes!
2. **ISP Violation:** `interface Printer { void print(); void scan(); void fax(); }` forces a cheap `BasicPrinter` to write empty/throwing `scan()` and `fax()` methods!

---

## Core Technical Intuition — Safe Substitution (LSP) & Focused Roles (ISP)

Core mental model:

> **"Never promise a behavior in a parent/interface that some child cannot safely fulfill (LSP), and split fat interfaces into minimal role capabilities (ISP)."**

```text
LSP FIX:                               ISP FIX:
       [ Document ]                    <<Printable>>   <<Scannable>>   <<Faxable>>
      (read / render)                        ▲               ▲
      /             \                  [BasicPrinter]  [AllInOnePrinter implements both]
[ReadOnlyDoc]  [EditableDoc (+save)]
```

---

## ☕ Standard Java Code Templates

### 1. Fixing the Classic `Rectangle` vs `Square` LSP Trap
```java
// ❌ Bad: Square extends Rectangle breaks setWidth(5); setHeight(4) -> expects area 20, gets 16!
// ✅ Good: Separate immutable/independent shapes implementing a shared Shape interface
public interface Shape {
    int area();
}

public class Rectangle implements Shape {
    private final int width, height;
    public Rectangle(int w, int h) { this.width = w; this.height = h; }
    public int area() { return width * height; }
}

public class Square implements Shape {
    private final int side;
    public Square(int side) { this.side = side; }
    public int area() { return side * side; }
}
```

### 2. Applying ISP (Role-Based Interfaces)
```java
public interface CashDispenser { void dispenseCash(int amount); }
public interface CheckDepositor { void depositCheck(Check check); }

// Basic ATM implements only CashDispenser; Full-Service ATM implements both!
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Testing caller expectations on `List<Bird>` when `Ostrich extends Bird` overrides `fly()` by throwing:

| Caller Code | With `Ostrich extends Bird` (`fly()` throws) | With `Flyable` interface split |
|-------------|----------------------------------------------|--------------------------------|
| `for (Bird b : birds) b.fly();` | 💥 **Runtime Crash on Ostrich!** | ✅ **Compile-time safety:** only `List<Flyable>` is passed to flight code! |

---

## 💡 Conceptual Depth Progression

```text
Subclasses Throwing UnsupportedOperationException
        ↓
LSP Rules (Preconditions can't strengthen; Postconditions can't weaken)
        ↓
Square-Rectangle & Bird-Ostrich Refactors
        ↓
ISP: Splitting Fat God-Interfaces into Role Capabilities
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Question | Answer |
|----------|--------|
| **How are LSP and ISP related?** | Violating ISP (forcing a class to implement methods it doesn't support) almost always *causes* an LSP violation (throwing `UnsupportedOperationException` in those dummy methods)! |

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

1. **Foundation:** Explain the **Liskov Substitution Principle** with the `Bird`/`Ostrich` or `Rectangle`/`Square` example.
2. **Foundation:** Explain **Interface Segregation Principle** with an `AllInOnePrinter` vs `SimplePrinter` example.
3. **Core:** In a `PaymentProcessor` LLD, `CardPayment` supports `refund()` while `CashOnDelivery` does not. How do you model this without breaking LSP or ISP? *(Extract `Refundable` interface!).*
4. **Core:** Why does `UnsupportedOperationException` inside an overridden method almost always signal an LSP/ISP bug?
5. **Interview Hidden:** Java's `Collections.unmodifiableList(list)` returns a `List` whose `.add()` method throws `UnsupportedOperationException`. Does Java's own `List` design technically violate ISP/LSP? Why did they do it anyway? *(Yes—practical trade-off to keep 1 `List` hierarchy instead of splitting `ReadOnlyList` vs `MutableList` in Java 1.2!).*

---

## 🏆 Mastery Criteria

- [ ] Spot LSP violations (`UnsupportedOperationException`, strengthened preconditions, broken invariants) immediately.
- [ ] Split bloated interfaces into minimal capability interfaces (ISP).

---

## ➡️ Next Step

Move to **[Section 03: Creational Design Patterns](../03-Creational-Design-Patterns/README.md)**!

