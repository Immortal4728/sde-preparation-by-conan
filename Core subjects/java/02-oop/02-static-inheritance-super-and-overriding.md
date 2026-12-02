# 02 — `static`, Inheritance, `super`, Overriding & `toString()`

> Separate **class-level shared state (`static`)** from **per-object state (instance)**, trace how parent and child constructors chain upward, and understand why `static` methods never participate in runtime polymorphism.

---

## 1. `static` vs. Instance Members

| Dimension | Instance Member | `static` Member |
|---|---|---|
| **Belongs to** | Each individual object on the Heap | The Class itself (loaded once) |
| **Lifetime / Sharing** | Separate copy per `new` object | Single shared copy across all instances |
| **Access** | Needs an object reference (`u.name`) | Called via class name (`User.count`) even with 0 objects |
| **Access to `this`** | Yes | **No** (`static` methods cannot access instance fields/methods directly!) |

### The 4 `static` Uses & Interview Traps
1. **`static` variable:** Shared counters/constants (`public static final double PI = 3.14159;`). *Warning:* a `static List` keeps referenced objects alive for the entire program lifetime (common memory leak source).
2. **`static` method:** Utility helpers (`Math.max`). **Trap 1:** Calling `u.staticMethod()` when `u == null` **does NOT throw NPE**—the compiler rewrites it to `User.staticMethod()` using the variable's static type!
3. **`static` block (`static { ... }`):** Runs **once** when the class is first initialized by the JVM (before any constructor or `main`).
4. **`static` nested class:** Does **not** hold a hidden outer-instance reference (`new Outer.Inner()`). Top-level classes cannot be `static`.

---

## 2. Inheritance (`extends`) & `super`

Inheritance expresses an **`IS-A`** relationship (`Dog extends Animal`).
- **Inheritance Types in Java:**
  - **Single** (`B extends A`), **Multilevel** (`C extends B extends A`), **Hierarchical** (`B extends A` and `C extends A`).
  - **Multiple / Hybrid:** Allowed **only via `implements` Interfaces** (not `extends` classes—prevents the C++ multi-class Diamond Problem).
- **`private` members:** Inherited conceptually in memory, **not directly accessible** in the subclass.
- **Every class extends `java.lang.Object` implicitly** (giving every object `toString()`, `equals()`, `hashCode()`, `getClass()`).

### Constructor Execution Order (`super(...)`)
1. Every constructor starts with an implicit `super()` if you don't write `this(...)` or `super(...)`.
2. **Parent constructor completes BEFORE child constructor body runs**—so parent state is valid before child initializes.
3. **Trap:** If `Parent` defines `Parent(int id)` with **no no-arg constructor**, any `Child` constructor without an explicit `super(id)` fails to compile!

---

## 3. Method Overriding, `toString()` & Method Hiding

```java
class Animal {
    static void info() { System.out.println("Animal static"); }
    void speak()       { System.out.println("Animal sound"); }
}

class Dog extends Animal {
    static void info() { System.out.println("Dog static"); } // HIDING, not overriding!
    @Override
    void speak()       { System.out.println("Woof"); }       // OVERRIDING!
}
```

Tracing `Animal a = new Dog();`:
- `a.speak()` $\rightarrow$ **`"Woof"`** (Runtime polymorphism dispatches based on actual Heap object `Dog`).
- `a.info()` $\rightarrow$ **`"Animal static"`** (`static` methods bind at **compile time** to reference type `Animal`!).

### Rules for Valid Method Overriding
1. Exact same method name and parameter list (always annotate with **`@Override`** so the compiler catches accidental typos/overloads!).
2. Return type must be the same or a **covariant subtype** (e.g., parent returns `Animal`, child returns `Dog`).
3. Access modifier **cannot be more restrictive** (e.g., `protected` $\rightarrow$ `public` is valid; `public` $\rightarrow$ `private` is illegal).
4. `final`, `private`, and `static` methods **cannot be overridden**.
5. Checked exceptions thrown by the child override cannot be broader than the parent's declaration.

### Why Override `toString()`?
`Object.toString()` returns `ClassName@hexHashCode` (useless for logs and debugging). Overriding `toString()` gives clean human-readable output whenever you print an object or log it.

---

## 🏆 Mastery Criteria

- [ ] Predict execution order across `static` blocks, instance initializers, `Parent()`, and `Child()`.
- [ ] Explain why `static` methods exhibit **method hiding**, not overriding.
- [ ] List all 5 method overriding rules (covariant return, visibility, `final`/`private`/`static`, checked exceptions).

---

**Next:** [03 — Encapsulation, Abstraction, Polymorphism & Composition](./03-encapsulation-abstraction-and-polymorphism.md)

