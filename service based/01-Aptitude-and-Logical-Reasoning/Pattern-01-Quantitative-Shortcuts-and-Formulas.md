# Pattern 1: Quantitative Shortcuts & Formulas

> Never write $x$ and $y$ equations when an **LCM total**, a **fraction multiplier**, or a **ratio trick** solves it in 15 seconds.

---

## 🔍 Beginner Audit: Textbook Algebra vs. Pattern Shortcuts

- ❌ **Textbook Time & Work:** *"A does $1/12$ work/day, B does $1/15$ work/day $\rightarrow 1/12 + 1/15 = \dots$"* (Slow fractions!).
- ✅ **LCM Unit Method:** Assume Total Work $= \text{LCM}(12, 15) = 60\text{ units}$. A does $5\text{ units/day}$, B does $4\text{ units/day}$. Together $= 9\text{ units/day} \rightarrow 60/9 = 6.67\text{ days}$! (Zero fractions!).

---

## Core Shortcut Patterns (All High-Yield Quant Topics)

### 1. Number System, Divisibility & HCF/LCM
- **Divisibility Rules:** `3`/`9` (sum of digits), `4` (last 2 digits), `8` (last 3 digits), `11` ($|\text{sum odd pos} - \text{sum even pos}|$ divisible by 11).
- **Unit Digit Cycle:** Last digit repeats every **4 powers** (`2,3,7,8` cycle length 4; `4,9` length 2; `0,1,5,6` stay same!). Compute `base^(exp % 4)` (if `% 4 == 0`, use power `4`).
- **HCF × LCM:** $\text{HCF}(a, b) \times \text{LCM}(a, b) = a \times b$.
  - Fraction LCM $= \frac{\text{LCM}(\text{numerators})}{\text{HCF}(\text{denominators})}$; Fraction HCF $= \frac{\text{HCF}(\text{numerators})}{\text{LCM}(\text{denominators})}$.

### 2. Percentages, Profit & Loss, SI & CI
- **Successive % Change:** $a + b + \frac{ab}{100}$ *(e.g. $+20\%$ then $-20\%$ $= 20 - 20 - \frac{400}{100} = -4\%$, never $0\%$!)*.
- **Profit / Loss Base:** Profit% & Loss% are **always** on **Cost Price (CP)**; Discount% is **always** on **Marked Price (MP)**.
  - $\frac{\text{CP}}{\text{MP}} = \frac{100 - \text{Discount}\%}{100 + \text{Profit}\%}$ *(Instant 1-step shortcut!)*.
- **SI vs CI Difference for 2 Years:** $\text{CI} - \text{SI} = P \left(\frac{R}{100}\right)^2$. *(For CI at rate $R\%$, compute year-by-year via fraction multiplier instead of big powers!)*.

### 3. Time & Work / Pipes & Cisterns
- **LCM Unit Method:** $\text{Total Work} = \text{LCM}(\text{days})$. Efficiency $= \text{Work} / \text{Days}$.
- **Man-Days Formula:** $\frac{M_1 \cdot D_1 \cdot H_1}{W_1} = \frac{M_2 \cdot D_2 \cdot H_2}{W_2}$.

### 4. Time, Speed & Distance (Trains, Boats)
- **Unit Conversion:** $\text{km/hr} \times \frac{5}{18} = \text{m/s}$; $\text{m/s} \times \frac{18}{5} = \text{km/hr}$.
- **Average Speed (Equal Distances):** $\frac{2ab}{a + b}$ *(Never $(a+b)/2$!)*.
- **Relative Speed:** Same direction $= |S_1 - S_2|$; Opposite direction $= S_1 + S_2$.
- **Train Crossing:** Pole/Man $\rightarrow$ distance $= L_{\text{train}}$; Platform/Train $\rightarrow$ distance $= L_1 + L_2$.
- **Boats:** Downstream $= B + S$; Upstream $= B - S \implies B = \frac{D + U}{2},\; S = \frac{D - U}{2}$.

### 5. Ratios, Mixtures, Averages, P&C & Probability
- **Weighted Average / Alligation Cross:** Ratio of quantities $= \frac{\text{Dearer} - \text{Mean}}{\text{Mean} - \text{Cheaper}}$.
- **P&C Essentials:** Arrangements $= {}^nP_r = \frac{n!}{(n-r)!}$; Selections $= {}^nC_r = \frac{n!}{r!(n-r)!}$; Circular permutations of $n$ distinct items $= (n-1)!$.
- **Probability:** $P(A \text{ or } B) = P(A) + P(B) - P(A \cap B)$; $P(\text{at least one}) = 1 - P(\text{none})$.

---

## 🎯 Timed Practice Drills (Target: < 60 Seconds Each)

1. What is the unit digit of $7^{2026}$?
2. A shopkeeper marks goods $25\%$ above CP and gives a $20\%$ discount. Profit or loss %?
3. A can finish work in 10 days, B in 15 days. Both work together for 4 days, then A leaves. How many more days does B need?
4. A car goes $A \rightarrow B$ at $40\text{ km/hr}$ and returns $B \rightarrow A$ at $60\text{ km/hr}$. Find average speed.
5. Difference between CI and SI on ₹10,000 at $10\%$ p.a. for 2 years?
6. In how many ways can the letters of `"APPLE"` be arranged so the two `P`s are always together?

<details>
<summary>💡 Reveal Step-by-Step Shortcut Answers</summary>

1. $2026 \bmod 4 = 2 \implies 7^2 = 49 \implies$ Unit digit **`9`**.
2. $+25 - 20 - \frac{500}{100} = 0\%$ (**No profit, no loss**).
3. Total work $= \text{LCM}(10, 15) = 30$. Eff: $A=3, B=2$. Together in 4 days $= 4 \times 5 = 20$. Remaining $= 10$. B alone $= 10 / 2 =$ **`5 days`**.
4. $\frac{2 \times 40 \times 60}{40 + 60} = \frac{4800}{100} =$ **`48 km/hr`**.
5. $10000 \times (10/100)^2 = 10000 \times 0.01 =$ **`₹100`**.
6. Tie `(PP)` as 1 block: `[A, (PP), L, E]` = 4 blocks $\implies 4! =$ **`24 ways`** (since P and P are identical, internal swap $= 1$).
</details>

---

## 🏆 Mastery Criteria

- [ ] Solve Time & Work via LCM units without writing fractions.
- [ ] Apply Successive %, Alligation, Relative Speed, and $\text{CI} - \text{SI}$ formulas from memory in under 45s.

---

## ➡️ Next Step

Move to **[Pattern 02: Logical Reasoning & Verbal](./Pattern-02-Logical-Reasoning-and-Verbal.md)**!

