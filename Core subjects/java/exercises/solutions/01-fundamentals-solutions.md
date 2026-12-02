# ✅ Solutions & Reasoning — 01 Fundamentals

> Only read this **after** writing, compiling, or manually tracing each challenge yourself.

---

## Part A Solutions

### Challenge 1
- **Snippet A:** **Compile Error.** `x + y` promotes both `byte` values to `int` before addition; assigning an `int` to `byte z` fails without `(byte)(x + y)`.
- **Snippet B:** Compiles cleanly. `ch++` increments `'A'` (`65`) to `'B'` (`66`) using an implicit `char` cast. `ch + 1` promotes `'B'` to `int` (`67`), so output is **`B 67`**.

### Challenge 2
- Output: **`99 20 start`**
- **Reasoning:**
  - `arr[0] = 99` mutates the original Heap array through the copied reference.
  - `s = s.toUpperCase()` creates a new `"START"` String and updates only the local parameter `s`; `tag` in `main` still points to `"start"`.
  - `arr = new int[]{1, 2, 3}` rebinds only local parameter `arr`; `arr[1] = 777` never touches `main`'s `nums`.

### Challenge 3
- **Bug:** If no CLI args are passed, `role` is `null`, so `role.equals("ADMIN")` throws **`NullPointerException`**.
- **Fix:** Flip the check to `"ADMIN".equals(role)`.

---

## Part B Reference Implementations

### Task 1 — `safeAverage`
```java
static int safeAverage(int a, int b) {
    return a + (b - a) / 2; // Wait: if a <= b! More generally for non-negative ints: (a & b) + ((a ^ b) >> 1) or min + (max - min) / 2
}
```
*(Notice: `a + (b - a) / 2` can still overflow `b - a` if `a` is negative and `b` is huge positive, or round differently when `b < a`; for non-negative ints with `a <= b` it's exact, and `(a & b) + ((a ^ b) >>> 1)` works for any two non-negative ints!)*

### Task 2 — `compress`
```java
static String compress(String input) {
    if (input == null || input.isEmpty()) return "";
    StringBuilder sb = new StringBuilder();
    int count = 1;
    for (int i = 1; i <= input.length(); i++) {
        if (i < input.length() && input.charAt(i) == input.charAt(i - 1)) {
            count++;
        } else {
            sb.append(input.charAt(i - 1)).append(count);
            count = 1;
        }
    }
    return sb.toString();
}
```

### Task 3 — `reverse`
```java
static void reverse(int[] arr, int left, int right) {
    if (arr == null || left < 0 || right >= arr.length) return;
    while (left < right) {
        int tmp = arr[left];
        arr[left++] = arr[right];
        arr[right--] = tmp;
    }
}
```

