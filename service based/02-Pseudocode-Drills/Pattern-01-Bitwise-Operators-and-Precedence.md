# Pattern 1: Bitwise Operators & Precedence Traps

> Almost 40% of Infosys & Capgemini pseudocode MCQs test **XOR (`^`), Left/Right Shift (`<<`, `>>`), Bitwise Complement (`~`), and Short-Circuiting (`&&`, `||`).**

---

## Core Bitwise Rules (Quick Reference)

| Operator | Rule | Example |
|----------|------|---------|
| **`&` (AND)** | `1` only if both bits are `1` | `6 & 3` $\rightarrow$ `110 & 011 = 010` (`2`) |
| **`|` (OR)** | `1` if at least one bit is `1` | `6 | 3` $\rightarrow$ `110 | 011 = 111` (`7`) |
| **`^` (XOR)** | `1` if bits **differ** (`x ^ x = 0`, `x ^ 0 = x`) | `6 ^ 3` $\rightarrow$ `110 ^ 011 = 101` (`5`) |
| **`<< k` (Left Shift)** | Multiplies by $2^k$ | `5 << 2` $= 5 \times 4 = 20$ |
| **`>> k` (Right Shift)** | Integer divides by $2^k$ (floors toward $-\infty$ for arithmetic shift) | `19 >> 2` $= 19 / 4 = 4$ |
| **`~x` (Bitwise NOT)** | Two's complement: **`~x = -(x + 1)`**! | `~5 = -6`, `~(-4) = 3` |

### Operator Precedence Hierarchy (High $\rightarrow$ Low)
1. `++ / --` (postfix, then prefix) & `! / ~`
2. `* / %` $\rightarrow$ `+ -`
3. `<< >>` (Bit shifts happen **after** `+ -`! Watch out: `1 + 2 << 1` = `3 << 1 = 6`!)
4. `< <= > >=` $\rightarrow$ `== !=`
5. `&` $\rightarrow$ `^` $\rightarrow$ `|`
6. `&&` $\rightarrow$ `||`
7. `= += -=`

---

## 🎯 8 Timed Pseudocode Drills (Bitwise & Expressions)

Trace each snippet completely by hand before checking!

### Drill 1
```text
Integer a = 5, b = 3, c = 1
if (a > b && ++c > 1)
    a = a ^ b
else
    a = a & b
Print(a + c)
```

### Drill 2
```text
Integer x = 0, y = 5
if (x != 0 && ++y > 5)
    Print("Yes ")
Print(y)
```

### Drill 3
```text
Integer p = 4, q = 6, r = 2
p = (p & q) + (q ^ r)
Print(p << 1)
```

### Drill 4
```text
Integer a = 7
Print(~a + (a >> 1))
```

### Drill 5 (Capgemini Classic: Precedence Trap!)
```text
Integer a = 2, b = 3, c = 4
a = b + c << 1
Print(a)
```

### Drill 6 (Swap via XOR Trick)
```text
Integer a = 9, b = 5
a = a ^ b
b = a ^ b
a = a ^ b
Print(a + " " + b)
```

### Drill 7 (OR Short-Circuit Trap)
```text
Integer x = 1, y = 10
if (x == 1 || ++y == 11)
    x = x + 5
Print(x + y)
```

### Drill 8 (Bitwise Trick inside Loop)
```text
Integer n = 13, count = 0
while (n > 0)
    count = count + (n & 1)
    n = n >> 1
Print(count)
```

<details>
<summary>💡 Reveal Trace & Answers (Drills 1–8)</summary>

1. **`8`**: `5 > 3` is true, `++c` runs (`c = 2`, `2 > 1` true) $\rightarrow$ `a = 5 ^ 3 = 101 ^ 011 = 110 (6)`. `6 + 2 = 8`.
2. **`5`**: `x != 0` is **false**, so `&&` **short-circuits**! `++y` NEVER runs! `y` stays `5`.
3. **`16`**: `4 & 6 = 100 & 110 = 4`. `6 ^ 2 = 110 ^ 010 = 100 (4)`. `p = 4 + 4 = 8`. `8 << 1 = 16`.
4. **`-5`**: `~7 = -(7 + 1) = -8`. `7 >> 1 = 3`. `-8 + 3 = -5`.
5. **`14`**: `+` binds tighter than `<<`! `(3 + 4) << 1 = 7 << 1 = 14`.
6. **`5 9`**: Standard XOR swap reverses `a` and `b` without a temp variable!
7. **`16`**: `x == 1` is **true**, so `||` **short-circuits**! `++y` NEVER runs (`y = 10`). `x` becomes `6`, `6 + 10 = 16`.
8. **`3`**: Brian Kernighan / bit-shift loop counts **set bits (`1`s)** in binary `13` (`1101` has three `1`s!).
</details>

---

## 🏆 Mastery Criteria

- [ ] Compute `&`, `|`, `^`, `~x`, `<<`, `>>` on 8-bit integers in under 10 seconds.
- [ ] Never fall for `&&` / `||` short-circuit side effects or `+` before `<<` precedence traps.

---

## ➡️ Next Step

Move to **[Pattern 02: Loops, Recursion & Scope Tracing](./Pattern-02-Loops-Recursion-and-Scope-Tracing.md)**!

