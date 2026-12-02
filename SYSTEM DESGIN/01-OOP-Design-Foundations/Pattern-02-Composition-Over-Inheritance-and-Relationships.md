# Pattern 2: Composition Over Inheritance & Relationships

> Avoid class explosion (`ElectricAutoTruck`, `GasManualCar`, `FlyingSwimmingDuck`) by **composing small swappable components (`HAS-A`)** instead of rigid inheritance trees (`IS-A`).

---

## 🔍 Beginner Audit: The Subclass Explosion Trap

Suppose you design `Duck` with `fly()` and `quack()`, then add `RubberDuck` (can't fly, squeaks) and `WoodenDuck` (can't fly, mute):

- ❌ **Inheritance Trap:** Either `RubberDuck` inherits `fly()` (broken!) or you create 8 subclasses for every combination of fly + sound! Plus, inheritance locks behavior at **compile time**—a character can't gain wings at runtime!
- ✅ **Composition (`HAS-A`):** `Duck` **holds** `FlyBehavior` and `QuackBehavior` interfaces! Any combination plugs in cleanly—and can even change at runtime!

---

## Core Technical Intuition — `IS-A` vs. `HAS-A` & UML Lifetimes

Core mental model:

> **"Use Inheritance ONLY when Subtype truly IS-A Parent everywhere forever; use Composition (`HAS-A`) whenever behavior might vary, combine, or swap."**

```text
1. INHERITANCE (Rigid Compile-Time Hierarchy):
   Vehicle ◄── Car ◄── ElectricCar ◄── SelfDrivingElectricCar  (Explosion!)

2. COMPOSITION (Flexible Runtime Plug-and-Play):
   Vehicle ──has──► Engine (GasEngine / ElectricEngine)
           ──has──► DrivingMode (Manual / Autonomous)

3. UML LIFETIME SPECTRUM:
   Association (Uses-A)  <──  Aggregation (Weak Has-A)  <──  Composition (Strong Owns-A)
   Teacher <-> Student        Library <>── Book              House <*>── Room
```

---

## ☕ Standard Java Code Template (Composition vs Inheritance)

```java
interface Engine { void start(); }
class ElectricEngine implements Engine { public void start() { /* silent start */ } }
class PetrolEngine   implements Engine { public void start() { /* ignite fuel */ } }

// Composition: Car HAS-A Engine (can swap engines or upgrade without subclassing Car!)
public class Car {
    private Engine engine;

    public Car(Engine engine) {
        this.engine = engine;
    }

    public void setEngine(Engine newEngine) {
        this.engine = newEngine; // Even swappable at runtime!
    }

    public void drive() {
        engine.start();
    }
}
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Checking **UML Lifetime Dependencies** (`Order` vs `Product` vs `OrderItem` in an e-commerce LLD):

| Relationship | Link Type | What Happens When `Order` Is Deleted? | Why? |
|--------------|-----------|---------------------------------------|------|
| `Order` $\rightarrow$ `OrderItem` | **Composition** | `OrderItem` is destroyed too | An `OrderItem` makes zero sense without its parent `Order` |
| `OrderItem` $\rightarrow$ `Product` | **Aggregation / Association** | `Product` stays alive in catalog! | Catalog products exist independently of any single order |

---

## 💡 Conceptual Depth Progression

```text
IS-A Inheritance Reuse
        ↓
Subclass Explosion & Fragile Base Class Problem
        ↓
HAS-A Composition (Delegation to Interfaces)
        ↓
UML Lifetimes (Association vs Aggregation vs Composition)
        ↓
Runtime Behavior Swapping
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Situation | Use Inheritance or Composition? | Why? |
|-----------|---------------------------------|------|
| **Adding multiple orthogonal dimensions (e.g., `Pizza` + toppings, `Notification` + channels)** | **Composition** | $M \times N$ combinations require $M + N$ classes with composition instead of $M \times N$ subclasses! |
| **True taxonomy with shared contract (`SavingAccount` / `CurrentAccount` $\rightarrow$ `Account`)** | **Shallow Inheritance (1–2 levels max)** | Genuine permanent `IS-A` relationship. |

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

1. **Foundation:** Contrast **Association**, **Aggregation**, and **Composition** with real entity examples.
2. **Foundation:** What is the **Fragile Base Class** problem in deep inheritance hierarchies?
3. **Core:** Refactor a 3-level hierarchy (`Car` $\rightarrow$ `GasCar`/`ElectricCar` $\rightarrow$ `ManualGasCar`/`AutoGasCar`/`ManualElectricCar`/`AutoElectricCar`) into clean Composition.
4. **Core:** Why did the Gang of Four famously say *"Favor object composition over class inheritance"*?
5. **Core:** In a `ParkingLot` LLD, should `ParkingLot` extend `ArrayList<ParkingFloor>` or hold `List<ParkingFloor>`? Why? *(Hold it! Extending `ArrayList` exposes `.clear()`, `.remove(0)` etc., destroying encapsulation!).*
6. **Interview Hidden:** You built `Stack extends Vector` (actually a real legacy Java mistake!). Now callers can call `stack.insertElementAt(x, 0)`, breaking LIFO! Name the design flaw and fix.
7. **Interview Hidden:** In a Chess/Game LLD, a `Pawn` promotes to a `Queen` mid-game. How does Composition (`Piece` holding `MoveStrategy`) handle this far better than replacing the object reference everywhere?

---

## 🏆 Mastery Criteria

- [ ] Spot inheritance abuse immediately and refactor into `HAS-A` Composition.
- [ ] Distinguish Association, Aggregation, and Composition lifetimes cleanly.

---

## ➡️ Next Step

Move to **[Section 02: SOLID Principles](../02-SOLID-Principles/README.md)**!

