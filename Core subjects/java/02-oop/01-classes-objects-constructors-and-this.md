# 01 — Classes, Objects, Constructors & `this`

> A class is a blueprint; an object is a runtime instance allocated on the Heap. Constructors exist to **guarantee an object starts in a valid state** before any caller uses it.

---

## 1. Object Creation Lifecycle

When Java executes `User u = new User("Alice");`:
1. **Allocate memory** on the Heap for all instance fields of `User`, zero-initializing them to defaults (`0`, `false`, `null`).
2. **Invoke the constructor** (which first invokes `super()` / `this(...)`, then runs instance initializers and constructor body).
3. **Return the object reference** and store it in local variable `u` on the Stack.

---

## 2. Constructors, Overloading & Chaining (`this()`)

- **Same name as the class, NO return type** (putting `void User()` turns it into a normal method!).
- **Default Constructor Trap:** If you define **zero** constructors, the compiler inserts a no-arg constructor `User() {}`. The moment you define **any** custom constructor (e.g., `User(String name)`), **the compiler stops generating the no-arg constructor**—calling `new User()` becomes a compile error unless you write it yourself.
- **Constructor Chaining (`this(...)`):** Eliminates duplicate setup logic across overloaded constructors:

```java
public class User {
    private final String name;
    private final String role;

    public User(String name) {
        this(name, "USER"); // Delegates to 2-arg constructor; MUST be line 1!
    }

    public User(String name, String role) {
        if (name == null || name.isBlank()) throw new IllegalArgumentException("Name required");
        this.name = name;   // `this` disambiguates field from parameter
        this.role = role;
    }
}
```

### What Is `this`?
Inside any instance method or constructor, `this` is an implicit reference pointing to **the current object on the Heap** on which the method/constructor was called.

---

## 3. Passing Objects to Methods & Arrays of Objects

### Passing Objects (Still Pass-by-Value!)
Passing `u` copies the **object reference** into the method parameter:
- Mutating `param.setRole("ADMIN")` updates the shared object seen by the caller.
- Reassigning `param = new User("Bob")` affects **only** the local parameter inside the method.

### Arrays of Objects Trap
```java
User[] users = new User[3];
// users[0].getName(); // NullPointerException!
```
`new User[3]` allocates an array of **3 `null` references**—zero `User` objects exist yet! You must instantiate each element (`users[0] = new User("Alice");`) before calling methods on it.

---

## 4. Common Mistakes & Edge Cases

1. **Accidentally writing `void ClassName()`:** Adding `void` compiles silently as a normal method, not a constructor!
2. **Calling `this(...)` on line 2:** Compile error—`this(...)` or `super(...)` must be the very first statement (and you cannot call both in the same constructor).
3. **Recursive constructor chaining:** `A() { this(1); }` and `A(int x) { this(); }` fails at compile time (`recursive constructor invocation`).

---

## 🏆 Mastery Criteria

- [ ] Trace every step of `new User("Alice")` across Stack and Heap.
- [ ] Explain why defining a parameterized constructor removes the implicit no-arg constructor.
- [ ] Explain why `User[] arr = new User[5];` does not construct 5 `User` objects.

---

**Next:** [02 — `static`, Inheritance, `super` & Overriding](./02-static-inheritance-super-and-overriding.md)

