# 02 — `final`, `instanceof`, `enum` & Nested Classes

> Control mutability with `final`, check runtime types safely with `instanceof`, replace brittle string constants with type-safe `enum`s, and avoid hidden outer-reference leaks in nested classes.

---

## 1. The `final` Keyword

| Applied To | Effect | Common Trap / Nuance |
|---|---|---|
| **Variable** | Assigned **at most once** (blank `final` field must be initialized in every constructor) | `final List<String> list = new ArrayList<>();` stops reassigning `list = ...`, **NOT** `list.add("x")`! |
| **Method** | Cannot be overridden by subclasses | Guarantees invariant security/behavior |
| **Class** | Cannot be extended (`String`, `Integer`, `LocalDate`) | Required step when designing truly immutable classes |

- **Effectively Final:** A local variable used inside a Lambda or Anonymous Class does not need the `final` keyword explicitly as long as its value is **never reassigned** after initialization.

### The 4 Rules to Build a Custom Immutable Class (Classic Interview Question)
1. Declare the class **`final`** so subclasses cannot override methods.
2. Make all fields **`private final`**.
3. Provide **no setter methods**.
4. Perform **defensive copies** for any mutable fields (e.g., `List`, `Date`, arrays) in **both** the constructor (`this.tags = List.copyOf(tags);`) and getters (`return List.copyOf(tags);`).

---

## 2. `instanceof` (And Pattern Matching)

Checks at **runtime** whether an object is an instance of a class/subclass or implements an interface (`null instanceof Anything` is always **`false`**, never throws NPE!).

```java
// Classic:
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}

// Java 16+ Pattern Matching (Cleaner, zero manual cast):
if (obj instanceof String s) {
    System.out.println(s.length());
}
```
*Design Note:* Heavy `if (x instanceof A) ... else if (x instanceof B)` chains usually signal missing polymorphism / OOP design!

---

## 3. Enums (Type-Safe Fixed Constants)

In Java, an `enum` is a **special class** (extending `java.lang.Enum`) with fixed singleton instances, fields, constructors (`private`!), and methods!

```java
public enum OrderStatus {
    PENDING(false),
    SHIPPED(false),
    DELIVERED(true),
    CANCELLED(true);

    private final boolean terminal;

    OrderStatus(boolean terminal) { // Always implicitly private
        this.terminal = terminal;
    }

    public boolean isTerminal() { return terminal; }
}
```
- **Why use `enum` instead of `String` constants (`"PENDING"`)?** Compile-time type safety (typos won't compile), safe `==` comparison, works cleanly in `switch`, and holds domain behavior/fields.
- **Useful methods:** `OrderStatus.values()`, `OrderStatus.valueOf("SHIPPED")`, `.name()`, `.ordinal()` (avoid persisting `.ordinal()` in DBs—reordering enum values breaks old DB rows!).

---

## 4. Nested Classes (Only What Matters for SDE-1)

| Type | Syntax | Holds Hidden Outer Reference? | When to Use |
|---|---|---|---|
| **Static Nested Class** | `static class Node {}` | **No** (`new Outer.Node()`) | Helper nodes (`HashMap.Node`, `LinkedList.Node`, `Builder`) — **default choice!** |
| **Non-Static Inner Class** | `class IteratorImpl {}` | **Yes** (implicitly holds `Outer.this`) | Only when the inner object genuinely needs access to outer instance fields (`ArrayList.Itr`) |
| **Anonymous Class** | `new Runnable() { ... }` | **Yes** (if inside instance method) | Mostly replaced by Lambdas for functional interfaces |

> **Memory Leak Warning:** Returning or storing a non-static inner class instance keeps the **entire outer object alive** in memory even if you never use it again! Prefer `static` nested classes unless outer state is required.

---

## 🏆 Mastery Criteria

- [ ] Explain why `final` on a reference variable protects the reference, not internal object mutability.
- [ ] Write an `enum` with fields, a constructor, and a method, and explain why `.ordinal()` is fragile in databases.
- [ ] Explain why `static class Node` is preferred over non-static `class Node` inside data structures.

---

**Next:** [03 — Generics, Type Erasure & Annotations](./03-generics-type-erasure-and-annotations.md)

