# 📎 Optional & Reference Topics (SDE-1 Situational)

> Small topics that occasionally pop up in interviews—kept concise so they don't bloat the main 9-module path.

---

## 1. Shallow Copy vs. Deep Copy & `Cloneable`
- **Shallow Copy:** Copies primitive fields, **but** shares references to nested mutable objects (mutating `copy.address.city` corrupts `original.address.city`).
- **Deep Copy:** Creates fresh independent copies of nested mutable objects too.
- **Why avoid Java `Cloneable`?** `Object.clone()` is `protected`, lacks generics, throws checked `CloneNotSupportedException`, and skips constructors. Prefer **Copy Constructors** (`new User(other)`) or static factory `copy()` methods!

## 2. Serialization & `serialVersionUID` (Conceptual)
- Converts an object graph into a byte stream (`Serializable`) for disk/network transfer.
- Mark sensitive or non-serializable fields (like passwords, thread pools, DB connections) **`transient`** so Java skips them during serialization.
- Declare `private static final long serialVersionUID = 1L;` so deserialization detects incompatible class changes predictably.

## 3. Essential Bitwise Operations (For DSA in Java)
- `(n & 1) == 1` $\rightarrow$ Check odd without `%`
- `x ^ x == 0` and `x ^ 0 == x` $\rightarrow$ Find unique element
- `x << k` ($\times 2^k$) vs `x >> k` (signed arithmetic right shift) vs **`x >>> k`** (unsigned zero-fill right shift—crucial in Java when shifting negative integers or avoiding overflow: `(low + high) >>> 1`!)

