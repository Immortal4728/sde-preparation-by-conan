# 02 — Primitive Types, Variables & Pass-by-Value

> **Java is ALWAYS pass-by-value. Never pass-by-reference.** Once you distinguish *what* a variable actually holds (a raw primitive value vs. a reference address to a Heap object), every method-call surprise disappears.

---

## 1. Primitive Types vs. Reference Types

Java divides every variable into two completely different categories:

### The 8 Primitives (Hold Actual Values)
| Type | Size | Range / Precision | Default (Field Only) | Interview Trap |
|---|---|---|---|---|
| `byte` | 8-bit | $-128$ to $127$ | `0` | Arithmetic promotes to `int` |
| `short` | 16-bit | $-32,768$ to $32,767$ | `0` | Arithmetic promotes to `int` |
| `int` | 32-bit | $-2^{31}$ to $2^{31}-1$ ($\approx \pm 2.14 \times 10^9$) | `0` | Silent wrap-around overflow |
| `long` | 64-bit | $-2^{63}$ to $2^{63}-1$ | `0L` | Large literals require `L` suffix (`10000000000L`) |
| `float` | 32-bit | IEEE 754 (~6–7 decimal digits) | `0.0f` | Requires `f` suffix (`3.14f`); imprecise |
| `double` | 64-bit | IEEE 754 (~15–16 decimal digits) | `0.0d` | `0.1 + 0.2 != 0.3`; never use for money |
| `char` | 16-bit | Unsigned UTF-16 code unit ($0$ to $65,535$) | `'\u0000'` | Can participate in arithmetic (`'a' + 1 == 98`) |
| `boolean` | Spec-defined | `true` or `false` | `false` | Cannot be cast to/from `int` (unlike C/C++) |

### Reference Types (Hold References to Objects on the Heap)
- Classes, Interfaces, Arrays, `String`, Records, Enums.
- Can hold `null` (pointing to no object). Calling a method or accessing a field on `null` throws **`NullPointerException`**.

---

## 2. Critical Rules: Initialization, Overflow & Casting

### Rule A: Local Variables Have NO Default Value
- **Instance/static fields** get default values (`0`, `false`, `null`).
- **Local variables** inside a method are **not initialized automatically**—reading an uninitialized local variable causes a **compile-time error**.

### Rule B: Silent Integer Overflow & Type Promotion
```java
int max = Integer.MAX_VALUE; // 2147483647
int overflowed = max + 1;    // -2147483648 (wraps silently in two's complement!)

byte a = 10;
byte b = 20;
// byte c = a + b;           // COMPILE ERROR: a + b promotes to int!
byte c = (byte) (a + b);     // Compiles: explicit narrowing cast required
```
- **DSA Impact:** In Binary Search, `(low + high) / 2` can overflow when `low + high > Integer.MAX_VALUE`. Always write `low + (high - low) / 2`.

### Rule C: Literal Types & Narrowing vs. Widening
- **Widening** (`byte → short → int → long → float → double`) happens implicitly.
- **Narrowing** (`double → int`, `int → byte`) requires an explicit cast `(type)` and can **truncate or wrap values** (e.g., `(byte) 130` becomes `-126`).
- **Literal Trap:** `long x = 3000000000;` fails to compile because `3000000000` is parsed as an `int` literal before assignment. Write `3000000000L`.

---

## 3. Pass-by-Value Execution Trace (The Most Important Mental Model)

When you pass an argument to a method, **Java copies the bits inside that variable into the method's parameter**:
- For a **primitive**, the copied bits are the **number itself**.
- For a **reference**, the copied bits are the **reference pointing to the Heap object**—NOT the object itself, and NOT a reference to the caller's variable!

```java
public class PassByValueDemo {
    public static void main(String[] args) {
        int x = 10;
        int[] arr = {1, 2, 3};

        mutate(x, arr);

        System.out.println("x = " + x);
        System.out.println("arr[0] = " + arr[0]);
    }

    static void mutate(int num, int[] data) {
        num = 99;
        data[0] = 500;
        data = new int[]{888, 999}; // Reassigns ONLY local parameter `data`!
    }
}
```

### Step-by-Step Stack & Heap Trace

| Step | Stack Frame (`main`) | Stack Frame (`mutate`) | Heap Objects |
|---|---|---|---|
| **1. Before call** | `x = 10`, `arr → Ref_A` | *(Does not exist yet)* | `Ref_A`: `[1, 2, 3]` |
| **2. Enter `mutate(x, arr)`** | `x = 10`, `arr → Ref_A` | `num = 10`, `data → Ref_A` *(copied ref!)* | `Ref_A`: `[1, 2, 3]` |
| **3. `num = 99; data[0] = 500;`** | `x = 10`, `arr → Ref_A` | `num = 99`, `data → Ref_A` | `Ref_A`: **`[500, 2, 3]`** |
| **4. `data = new int[]{888, 999};`** | `x = 10`, `arr → Ref_A` | `num = 99`, **`data → Ref_B`** | `Ref_A`: `[500, 2, 3]`<br>`Ref_B`: `[888, 999]` |
| **5. Return to `main`** | `x = 10`, `arr → Ref_A` | *(Frame popped!)* | `Ref_A`: `[500, 2, 3]`<br>`Ref_B`: unreachable (GC eligible) |

**Final Output:** `x = 10`, `arr[0] = 500`.

---

## 4. Common Mistakes & Edge Cases

1. **Writing a `swap(int a, int b)` method in Java:** Fails completely—only swaps local parameter copies inside `swap`. (In Java, you swap array indices `swap(arr, i, j)` or wrap values).
2. **`0.1 + 0.2 == 0.3`:** Evaluates to **`false`** (`0.30000000000000004`). Use `BigDecimal` (constructed from `String`, e.g., `new BigDecimal("0.1")`) or integer cents (`long`) for money.
3. **Compound assignment hidden cast:** `byte b = 10; b += 5;` compiles **without** explicit cast because `+=` inserts an implicit narrowing cast `(byte)(b + 5)`, whereas `b = b + 5;` fails to compile.

---

## 5. Try It Yourself (Experiments & Exercises)

- Run the binary experiments in [Debugging Lab 01](../debugging-lab/01-fundamentals-experiments.md) (overflow wrap-around, float precision error, and reference reassignment).
- Complete Challenges 1–4 in [Fundamentals Exercises](../exercises/01-fundamentals-challenges.md) from a blank editor.

---

## 🏆 Mastery Criteria

- [ ] Predict the output of any primitive + array/object reassignment snippet with a Stack/Heap trace table.
- [ ] Explain why Java is strictly pass-by-value even though `arr[0] = 500` modifies the caller's array.
- [ ] Catch literal `long` omissions, `byte/short` promotion errors, and `Integer.MAX_VALUE` overflow traps on sight.

---

**Next:** [03 — Strings, Immutability & String Pool](./03-strings-immutability-and-string-pool.md)

