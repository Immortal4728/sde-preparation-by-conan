# ✅ Solutions & Reasoning — 02 OOP

---

## Part A Solutions

### Challenge 1
- **Output:** `1 4 2 3 5 7 6 `
- **Reasoning:**
  1. Class loading/initialization initializes `Base` static (`1`), then `Derived` static (`4`).
  2. `new Derived()` calls `this(99)`, which implicitly calls `super()` (`Base()`).
  3. `Base` instance block (`2`) + `Base()` (`3`) complete first.
  4. `Derived` instance block (`5`) runs before `Derived(int x)` body (`7`), then returns to `Derived()` body (`6`).

### Challenge 2
- **Output:** **`false`**
- **Reasoning:** `Item` wrote `equals(Item)` instead of `equals(Object)`—that **overloaded** `equals` instead of **overriding** `Object.equals(Object)`! Because `a` and `b` have static type `Object`, `Object.equals(Object)` ran (comparing `==` addresses). Always use `@Override` so the compiler catches this bug!

---

## Part B Reference Notes

- **Task 1:** Inject `PaymentMethod` via constructor into `OrderCheckout(PaymentMethod method)`. Adding new methods requires zero changes to `OrderCheckout`.
- **Task 2:** Keep `data` and `top` `private`; never write a `getData()` returning the internal `int[]` directly (or return `Arrays.copyOf(data, top)` if needed).

