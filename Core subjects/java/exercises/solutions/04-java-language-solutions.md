# ✅ Solutions & Reasoning — 04 Java Language Concepts

---

## Challenge 1
- **Output:** `true false true`
- **Reasoning:**
  - `x == y` (`100`) is `true` (within `-128..127` `IntegerCache`).
  - `p == q` (`1000`) is `false` (two distinct Heap `Integer` objects).
  - `p == r` (`1000 == int 1000`) is **`true`** because comparing a Wrapper to a primitive unboxes `p` to `int` automatically!

## Challenge 2
- **Line 1:** Compiles (`Number` is upper bound of `? extends Number`).
- **Line 2:** **Fails to compile!** `producer` might actually be a `List<Double>`, so adding an `Integer` could corrupt it.
- **Line 3:** Compiles (`consumer` is guaranteed to accept `Integer`, since its actual type is `Integer` or a supertype like `Number`/`Object`).
- **Line 4:** **Fails to compile!** Reading from `? super Integer` returns `Object`, not `Integer`, because the underlying list might be `List<Object>`.

## Challenge 3 — `Pair<K, V>`
```java
import java.util.Objects;

public final class Pair<K, V> {
    private final K first;
    private final V second;

    public Pair(K first, V second) {
        this.first = first;
        this.second = second;
    }

    public K getFirst()  { return first; }
    public V getSecond() { return second; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Pair<?, ?> other)) return false;
        return Objects.equals(first, other.first) && Objects.equals(second, other.second);
    }

    @Override
    public int hashCode() {
        return Objects.hash(first, second);
    }

    @Override
    public String toString() {
        return "(" + first + ", " + second + ")";
    }
}
```

