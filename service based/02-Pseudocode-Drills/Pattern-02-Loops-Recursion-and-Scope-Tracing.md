# Pattern 2: Loops, Recursion & Scope Tracing

> Master the trickiest OA pseudocode questions: **halving/nested loops, double-branch recursion trees, `static` variables across calls, and `continue`/`break` skips.**

---

## Core Technical Intuition — How to Trace Recursion & Loops Without Mistakes

```text
1. RECURSION TREE METHOD (Never guess!):
   fun(3):
     ├── Print 3   (Pre-order: runs going DOWN)
     ├── fun(2)
     └── Print 3   (Post-order: runs coming UP!)

2. LOOP ITERATION FORMULA:
   - for (i = 1; i <= n; i = i * 2)  ──► Runs ~log2(n) times!
   - Nested where inner resets or depends on i ──► Build an explicit (i, j, sum) trace table!
```

---

## 🎯 8 Timed Pseudocode Drills (Loops, Recursion & Scope)

### Drill 1 (Pre + Post Recursion Print)
```text
fun(Integer n):
    if (n <= 0) return
    fun(n - 1)
    Print(n + " ")
    fun(n - 1)

// Call: fun(3)
```

### Drill 2 (`static` Variable Trap in Recursion!)
```text
fun(Integer n):
    static Integer s = 0
    if (n <= 0) return 0
    s = s + 1
    return fun(n - 1) + s

// Call: Print(fun(3))
```

### Drill 3 (Mystery Algorithm — What Does This Compute?)
```text
fun(Integer a, Integer b):
    if (b == 0) return a
    return fun(b, a % b)

// Call: Print(fun(48, 18))
```

### Drill 4 (Loop `continue` + Increment Trap)
```text
Integer i = 0, sum = 0
while (i < 6):
    i = i + 1
    if (i % 2 == 0) continue
    sum = sum + i
Print(sum)
```

### Drill 5 (Doubling Step + Inner Loop)
```text
Integer count = 0
for i = 1 to 16 (step: i = i * 2):
    for j = 1 to i (step: j = j + 1):
        count = count + 1
Print(count)
```

### Drill 6 (Integer Division Loop)
```text
Integer a = 243, b = 10, res = 0
while (a > 0):
    res = res * 10 + (a % b)
    a = a / b   // Integer division
Print(res)
```

### Drill 7 (Pass-by-Value vs Global Scope)
```text
Integer x = 10
change(Integer x):
    x = x + 20
    return x

main():
    Integer y = change(x)
    Print(x + " " + y)
```

### Drill 8 (Double-Pointer / Array Mutation)
```text
Integer arr[] = {2, 4, 6, 8, 10}
for i = 0 to 3:
    arr[i + 1] = arr[i] + arr[i + 1]
Print(arr[4] - arr[1])
```

<details>
<summary>💡 Reveal Trace & Answers (Drills 1–8)</summary>

1. **`1 2 1 3 1 2 1`**: In-order traversal of a full binary tree of height 3 (`fun(1)->1`, `fun(2)->1 2 1`, `fun(3)->1 2 1 3 1 2 1`).
2. **`9`**: `static s` increments BEFORE each recursive call (`fun(3): s=1`, `fun(2): s=2`, `fun(1): s=3`, `fun(0)` returns `0`). Now when unwinding, `s` is **already `3`** for all 3 frames! So `0 + 3 + 3 + 3 = 9`! *(Huge Infosys/Capgemini classic!)*
3. **`6`**: Euclidean GCD algorithm (`GCD(48, 18) -> GCD(18, 12) -> GCD(12, 6) -> GCD(6, 0) = 6`).
4. **`9`**: Odd numbers `1 + 3 + 5 = 9` (`i` increments before `continue`, so no infinite loop).
5. **`31`**: `i` takes values `1, 2, 4, 8, 16`. Inner loop runs `1 + 2 + 4 + 8 + 16 = 31` times!
6. **`342`**: Classic digit reversal loop!
7. **`10 30`**: Parameter `x` shadows global `x` inside `change` (pass-by-value), so global `x` stays `10` while `y` receives `30`.
8. **`24`**: Running Prefix Sum! `arr` becomes `{2, 6, 12, 20, 30}`. `arr[4] - arr[1] = 30 - 6 = 24`.
</details>

---

## 🏆 Mastery Criteria

- [ ] Draw binary recursion trees cleanly without skipping return frames.
- [ ] Catch `static` variable retention on unwinding vs local stack variables immediately.

---

## ➡️ Next Step

Move to **[Section 03: STAR Behavioral & HR](../03-STAR-Behavioral-and-HR/README.md)** to turn your real projects & struggle stories into crisp interview answers!

