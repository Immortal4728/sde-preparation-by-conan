# 03 — Encapsulation, Abstraction, Polymorphism & Composition

> Good OOP isn't deep inheritance trees—it is **protecting state (Encapsulation), programming to Interfaces (Abstraction), swapping behavior at runtime (Polymorphism), and wiring components via `HAS-A` (Composition).**

---

## 1. Encapsulation & Access Modifiers

Keep fields `private` and validate state transitions inside domain methods instead of exposing raw fields or blind setters.

| Modifier | Same Class | Same Package | Subclass (Other Pkg) | Everywhere |
|---|---|---|---|---|
| `private` | ✅ | ❌ | ❌ | ❌ |
| *(default / package-private)* | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

---

## 2. Abstraction: Abstract Class vs. Interface

| Dimension | `abstract class` | `interface` (Java 8+) |
|---|---|---|
| **State & Constructors** | Can have instance fields (`private/protected`) & constructors | `public static final` constants only; **no constructors** |
| **Methods** | Abstract + concrete instance methods | Abstract + `default` + `static` + `private` (Java 9+) methods |
| **Multiple Inheritance** | Class `extends` **at most 1** | Class `implements` **many** |
| **Design Intent** | Shared base identity & state (`AbstractAccount`) | Behavioral contract/capability (`Comparable`, `PaymentGateway`) |

### Interface Diamond Conflict (Java 8+)
If a class implements `A` and `B`, and both define a `default void run()` method, **compilation fails** until the implementing class explicitly overrides `run()` (optionally delegating via `A.super.run()`).

---

## 3. Polymorphism & Dynamic Method Dispatch

- **Compile-Time Polymorphism (Overloading):** Resolved by the compiler using parameter types.
- **Runtime Polymorphism (Overriding / Dynamic Dispatch):**
  ```java
  PaymentGateway gw = getSelectedGateway(); // Returns UpiGateway or CardGateway at runtime
  gw.pay(500);
  ```
  The compiler verifies `PaymentGateway` declares `pay(double)`. At runtime, the JVM inspects the **actual Heap object** (`UpiGateway`) and invokes `UpiGateway.pay(500)`.

### Field Shadowing Trap (Fields Are NOT Polymorphic!)
```java
class Parent { int val = 10; void print() { System.out.println("P"); } }
class Child extends Parent { int val = 20; @Override void print() { System.out.println("C"); } }

Parent p = new Child();
System.out.println(p.val); // Prints 10! (Bound to Reference type Parent at compile time)
p.print();                 // Prints C!  (Dispatched to Heap object Child at runtime)
```

---

## 4. Composition & Aggregation (Favor `HAS-A` Over `IS-A`)

- **Inheritance (`IS-A`):** Rigid compile-time coupling. Deep trees break subclasses when parent behavior changes (**Fragile Base Class**). Also causes subclass explosion when features combine (`GasCar`, `ElectricCar`, `AutoGasCar`, `AutoElectricCar`).
- **Composition (Strong `HAS-A`):** Parent owns child components (`Order` owns `OrderItem`s; deleting `Order` destroys items). Lets you inject and swap strategies at runtime (`Car` holds an `Engine` interface).
- **Aggregation (Weak `HAS-A`):** Container references independent objects (`Department` holds `List<Professor>`; professors survive if department closes).

---

## 🏆 Mastery Criteria

- [ ] Trace `Parent p = new Child()` for instance methods, `static` methods, and fields without hesitation.
- [ ] Explain when to choose `abstract class` vs `interface` and how Java resolves `default` method conflicts.
- [ ] Contrast Inheritance vs Composition vs Aggregation with concrete lifetime examples.

---

**Next:** [Module 03 — JVM & Memory Fundamentals](../03-jvm-and-memory/README.md)

