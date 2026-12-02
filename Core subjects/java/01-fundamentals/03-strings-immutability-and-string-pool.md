# 03 — Strings, Immutability & The String Pool

> `String` is an immutable object in Java. Understanding **why** it is immutable, how the **String Pool** saves memory, and why loop concatenation (`+=`) degrades to **$O(N^2)$** solves both DSA timeouts and classic backend interview questions.

---

## 1. What It Is & Why `String` Is Immutable

Once a `String` object is created in memory, **its character sequence can never be modified.**
Every transformation method (`toUpperCase()`, `trim()`, `substring()`, `replace()`, `+`) allocates and returns a **new `String` object** (unless the result is identical and the implementation returns `this`).

### Why Java Designers Made `String` Immutable
1. **String Pool Sharing (Memory Efficiency):** Multiple variables pointing to `"ERROR"` share the exact same pooled object safely—if one caller could edit `"ERROR"` in-place, every unrelated variable pointing to it would silently corrupt!
2. **Thread Safety:** Immutable objects require **zero synchronization** across threads because no thread can ever mutate them.
3. **Hash Caching & Map Key Safety:** `String` caches its `hashCode()` after first computation. Because its contents never change, it is a safe key in `HashMap` and `HashSet`.
4. **Security:** File paths, database URLs, and class names are passed as `String`s—no concurrent thread can secretly swap `"/public/file"` to `"/etc/passwd"` after validation.

---

## 2. String Pool vs. Heap Allocation (`==` vs. `.equals()`)

```java
String s1 = "java";              // Stored in / reused from String Pool
String s2 = "java";              // Reuses the SAME pooled object as s1
String s3 = new String("java");  // Forces a BRAND-NEW String object on regular Heap
String s4 = s3.intern();         // Returns reference to the pooled "java" object
```

```text
   STACK                             HEAP
┌───────────┐                 ┌───────────────────────────────────┐
│ s1 ───────┼──────────┬─────►│ [String Pool]   "java"  (Ref_Pool)│
│ s2 ───────┼──────────┤      │                          ▲        │
│ s4 ───────┼──────────┘      └──────────────────────────┼────────┘
│           │                                            │
│ s3 ───────┼────────────────►  [Heap Object]   "java"  (Ref_Heap)
└───────────┘
```

- **`s1 == s2`** $\rightarrow$ **`true`** (same reference `Ref_Pool`)
- **`s1 == s3`** $\rightarrow$ **`false`** (`Ref_Pool != Ref_Heap` — different objects!)
- **`s1 == s4`** $\rightarrow$ **`true`** (`.intern()` returns the pooled reference)
- **`s1.equals(s3)`** $\rightarrow$ **`true`** (`.equals()` compares actual characters!)

> **Rule:** Always compare `String` content with `.equals()`, never `==`.

---

## 3. Execution & Complexity Trap: `+=` vs. `StringBuilder`

Look closely at what happens inside a loop:

```java
// ❌ O(N^2) time & massive garbage creation:
String res = "";
for (int i = 0; i < n; i++) {
    res += 'a'; // Creates a brand-new String copy of size (i + 1) every iteration!
}

// ✅ O(N) amortized time using mutable StringBuilder:
StringBuilder sb = new StringBuilder();
for (int i = 0; i < n; i++) {
    sb.append('a'); // Appends into a resizable internal array
}
String finalResult = sb.toString();
```

### Why `res += 'a'` Is $O(N^2)$
At step `1`, it copies 1 char; step `2`, copies 2 chars; ... step `N`, copies $N$ chars:
$$1 + 2 + 3 + \dots + N = \frac{N(N+1)}{2} = O(N^2)$$
For $N = 10^5$ in a DSA problem, `+=` inside a loop causes **Time Limit Exceeded (TLE)**!

---

## 4. `String` vs. `StringBuilder` vs. `StringBuffer`

| Feature | `String` | `StringBuilder` | `StringBuffer` |
|---|---|---|---|
| **Mutability** | Immutable | **Mutable** | **Mutable** |
| **Thread Safety** | Thread-safe (immutable) | **Not thread-safe** | Thread-safe (`synchronized` methods) |
| **Performance** | Slow for repeated edits | **Fastest** (use in 99% of code / DSA) | Slower than `StringBuilder` (lock overhead) |

---

## 5. Common Mistakes & Edge Cases

1. **Forgetting to capture return values:**
   ```java
   String s = "  hello  ";
   s.trim();                 // Ignored return value! `s` is STILL "  hello  "!
   s = s.trim();             // Correct
   ```
2. **Compile-time constant folding vs. runtime concatenation:**
   - `"ja" + "va" == "java"` is **`true`** because the compiler folds string literals at compile time.
   - `String p = "ja"; String q = p + "va";` $\rightarrow$ `q == "java"` is **`false`**, because runtime concatenation allocates a new `String` object on the Heap!
3. **`null` safety in `.equals()`:** Calling `input.equals("ADMIN")` throws `NullPointerException` if `input` is `null`. Write **`"ADMIN".equals(input)`**—it safely returns `false`!
4. **Calling `.substring(start, end)` bounds:** `start` is inclusive, `end` is exclusive (`"hello".substring(1, 4)` $\rightarrow$ `"ell"`). Passing `end > length()` throws `StringIndexOutOfBoundsException`.

---

## 6. Try It Yourself

- Run the String Pool & `StringBuilder` timing experiment in [Debugging Lab 01](../debugging-lab/01-fundamentals-experiments.md).
- Solve the string tracing and implementation exercises in [Fundamentals Exercises](../exercises/01-fundamentals-challenges.md).

---

## 🏆 Mastery Criteria

- [ ] Explain why `String` is immutable (4 concrete engineering reasons).
- [ ] Predict `==` vs `.equals()` for literals, `new String()`, `.intern()`, and compile-time vs runtime `+`.
- [ ] Explain mathematically why loop concatenation is $O(N^2)$ and write clean `StringBuilder` code in DSA.

---

**Next:** [04 — Arrays, Methods, Overloading & Scope](./04-arrays-methods-overloading-and-scope.md)

