# 🎯 Exercises 02 — Object-Oriented Programming

> Complete independently before checking [OOP Solutions](./solutions/02-oop-solutions.md).

---

## Part A: Output Prediction & Code Diagnostics

### Challenge 1 — Constructor Chaining & Order
Predict the exact output:
```java
class Base {
    static { System.out.print("1 "); }
    { System.out.print("2 "); }
    Base() { System.out.print("3 "); }
}

class Derived extends Base {
    static { System.out.print("4 "); }
    { System.out.print("5 "); }
    Derived() {
        this(99);
        System.out.print("6 ");
    }
    Derived(int x) { System.out.print("7 "); }
}

public class InitOrder {
    public static void main(String[] args) {
        new Derived();
    }
}
```

### Challenge 2 — Overloading vs. Overriding Trap
What prints here? (Look carefully at the parameter type of `equals`!)
```java
class Item {
    int id;
    Item(int id) { this.id = id; }

    public boolean equals(Item other) {
        return this.id == other.id;
    }
}

public class DispatchTest {
    public static void main(String[] args) {
        Object a = new Item(5);
        Object b = new Item(5);
        System.out.println(a.equals(b));
    }
}
```

---

## Part B: Blank-Editor Design Tasks

### Task 1 — Polymorphic Payment Processor (Composition + Interface)
Design `OrderCheckout` that depends on a `PaymentMethod` interface (`boolean pay(double amount)`). Implement `UpiPayment` and `CardPayment` without any `if-else` type checks inside `OrderCheckout`.

### Task 2 — Safe Array Wrapper (Defensive Encapsulation)
Create a `FixedStack` class backed by `private int[] data` that enforces capacity limits (`IllegalStateException` on overflow/underflow) and returns a safe `toString()` representation without leaking internal array references.

