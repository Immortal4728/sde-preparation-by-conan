# 01 — Wrapper Classes, Autoboxing & `equals()` / `hashCode()`

> Primitives are fast and lightweight, **but** Java Collections (`List`, `Map`, `Set`) only store **Objects**. Wrapper classes bridge that gap—bringing subtle caching, `null`-unboxing, and equality traps with them.

---

## 1. Wrapper Classes, Autoboxing & Parsing

| Primitive | Wrapper (`java.lang`) | Parsing (`String` $\rightarrow$ primitive) | Conversion (`String` $\rightarrow$ Wrapper) |
|---|---|---|---|
| `int` | `Integer` | `Integer.parseInt("42")` | `Integer.valueOf("42")` |
| `long` | `Long` | `Long.parseLong("42")` | `Long.valueOf("42")` |
| `double` | `Double` | `Double.parseDouble("3.14")` | `Double.valueOf("3.14")` |
| `boolean` | `Boolean` | `Boolean.parseBoolean("true")` | `Boolean.valueOf("true")` |
| `char` | `Character` | `s.charAt(0)` | `Character.valueOf(c)` |

### 3 High-Yield Wrapper Traps
1. **`Integer` Cache (`-128` to `127`):**
   ```java
   Integer a = 127, b = 127;
   Integer c = 200, d = 200;
   System.out.println(a == b);      // true  (cached Integer objects!)
   System.out.println(c == d);      // false (two separate Heap objects!)
   System.out.println(c.equals(d)); // true  (compares values!)
   ```
   **Lesson:** Never compare `Integer` / `Long` objects with `==` (especially in DSA `HashMap`/`List` comparisons!). Always use `.equals()`.
2. **Null Unboxing NPE:**
   ```java
   Integer count = map.get("missing"); // returns null
   int x = count;                      // NullPointerException! (calls count.intValue())
   ```
3. **Loop Autoboxing Overhead:** `Long sum = 0L; for (...) sum += i;` boxes a new `Long` object on every iteration—always use primitive `long` for arithmetic!

---

## 2. `==` vs. `.equals()` & The `equals()` / `hashCode()` Contract

- **`==`:** Compares Stack values (raw bits for primitives; reference equality for objects).
- **`.equals(Object o)`:** Logical content equality. Default `Object.equals()` falls back to `==` unless overridden!

### The Sacred Contract (Critical for `HashMap` & `HashSet`)
1. **Consistent:** Multiple calls return the same result if fields don't change.
2. **Symmetry & Reflexivity:** `a.equals(b) == b.equals(a)`, `a.equals(a) == true`, `a.equals(null) == false`.
3. **HashCode Consistency:** **If `a.equals(b)` is `true`, then `a.hashCode() == b.hashCode()` MUST be `true`!**
   *(Reverse is NOT required: two unequal objects CAN have the same `hashCode()` — a hash collision).*

### Standard Safe Implementation
```java
import java.util.Objects;

public class Point {
    private final int x, y;
    public Point(int x, int y) { this.x = x; this.y = y; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Point other)) return false;
        return this.x == other.x && this.y == other.y;
    }

    @Override
    public int hashCode() {
        return Objects.hash(x, y);
    }
}
```
- **Why does overriding `equals()` without `hashCode()` break `HashSet`/`HashMap`?** Because `HashMap` checks the **bucket (`hashCode()`) first**! Two equal `Point(1, 2)` instances with different `Object.hashCode()` land in different buckets—so `set.contains(new Point(1, 2))` returns `false`!

---

## 🏆 Mastery Criteria

- [ ] Explain why `Integer` `127 == 127` is `true` while `200 == 200` is `false`.
- [ ] Write a bug-free `equals(Object)` and `hashCode()` pair from a blank editor.
- [ ] Explain step-by-step why breaking the `equals()`/`hashCode()` contract corrupts `HashSet`/`HashMap`.

---

**Next:** [02 — `final`, `instanceof`, `enum` & Nested Classes](./02-final-instanceof-enums-and-nested-classes.md)

