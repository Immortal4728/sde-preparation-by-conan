# 04 — Arrays, Methods, Overloading, Scope & Varargs

> Arrays give Java $O(1)$ indexed access in contiguous memory. Understanding how method signatures resolve at compile time, how local stack scopes end, and how operators/control flow short-circuit prevents silent bugs in DSA and interviews.

---

## 1. Operators & Control Flow Traps (High-Yield Only)

- **Short-Circuiting (`&&` and `||`):**
  - `if (arr != null && arr.length > 0)` is safe because `&&` stops immediately if `arr != null` is `false`.
  - Using `||` (`arr != null || arr.length > 0`) throws `NullPointerException` when `arr` is `null`!
- **Enhanced `switch` (`->`):** No fall-through (`break` is automatic) and can return values directly.
- **`break` vs `continue`:** `break` exits the innermost loop; `continue` skips the rest of the current iteration and jumps to the loop update/condition.
- **Braceless `if`:** Without `{ }`, `if` controls only the very next statement—an `else` always pairs with the **nearest unmatched `if`**.

---

## 2. Arrays & 2D Arrays in Memory

```java
int[] arr = new int[4];       // Heap allocation: [0, 0, 0, 0]
String[] names = new String[3]; // Heap allocation: [null, null, null]
```

- **Contiguous Storage & $O(1)$ Indexing:** Primitive elements sit sequentially; `arr[i]` jumps directly by index offset in $O(1)$ time.
- **Fixed Capacity:** Once allocated, `arr.length` cannot grow. Resizing requires allocating a new array and copying (`Arrays.copyOf`, or using `ArrayList`).
- **2D Arrays Are Arrays of Arrays:**
  `int[][] grid = new int[3][4];` creates a 3-element array of references, each pointing to a separate `int[4]` array on the Heap (`grid.length == 3`, `grid[0].length == 4`). Rows can even have unequal lengths (jagged arrays).
- **Printing Traps:** `System.out.println(arr)` prints an internal type+hash string (`[I@15db9742`). Use `Arrays.toString(arr)` or `Arrays.deepToString(grid)`.

---

## 3. Methods, Overloading & Variable Scope

### Method Overloading Rules (Compile-Time Resolution)
Multiple methods in the same class can share a name **if and only if their parameter lists differ** (number, type, or order of parameters).

- **Return type is NOT part of the signature:**
  ```java
  int compute(int x) { return x; }
  // double compute(int x) { return x; } // COMPILE ERROR: duplicate method!
  ```
- **Overload Resolution Order:** Exact primitive match $\rightarrow$ Widening (`int` $\rightarrow$ `long`/`double`) $\rightarrow$ Autoboxing (`int` $\rightarrow$ `Integer`) $\rightarrow$ Varargs (`int...`).

### Variable Scope & Shadowing
- **Block/Local Scope:** Declared inside `{ }` or a method; lives on the thread's Stack frame and is destroyed when the block/method exits.
- **Instance/Class Scope:** Declared inside a class; lives as long as the object (instance) or loaded class (`static`).
- **Shadowing:** A local variable or parameter with the same name as a field hides the field inside that method unless qualified with `this.field`.

---

## 4. Varargs (`...`)

Varargs allows a method to accept zero, one, or multiple arguments of the same type—or an array directly:

```java
static int sum(String label, int... nums) { // Inside, `nums` is simply an `int[]`!
    int total = 0;
    for (int n : nums) total += n;
    return total;
}
```
- **Rules:**
  1. At most **one** varargs parameter per method.
  2. It **must be the last parameter** in the parameter list.
  3. **Ambiguity Trap:** Overloading `m(int... a)` alongside `m(int x, int... a)` fails to compile on `m(1)` because both match!

---

## 5. Try It Yourself

1. **Blank-Editor Task:** Write a method `int[][] transpose(int[][] matrix)` that handles rectangular ($R \times C$) matrices and `null`/empty guards cleanly.
2. **Prediction Check:** Overload `void test(long x)` and `void test(Integer x)` and call `test(5)`. Which one runs, and why? *(Widening `int -> long` beats boxing `int -> Integer`!)*

---

## 🏆 Mastery Criteria

- [ ] Explain why `arr[i]` is $O(1)$ and why 2D Java arrays can be jagged.
- [ ] Identify invalid method overloads (return-type-only differences, varargs ambiguity).
- [ ] Predict overload resolution between widening, autoboxing, and varargs.

---

**Next:** [Module 02 — Object-Oriented Programming](../02-oop/README.md)

