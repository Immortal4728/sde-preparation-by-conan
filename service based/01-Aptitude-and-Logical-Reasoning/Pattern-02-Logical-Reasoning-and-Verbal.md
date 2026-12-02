# Pattern 2: Logical Reasoning & Verbal Ability

> Eliminate guesswork on Syllogisms, Blood Relations, Seating Arrangements, Number Series, Clocks/Calendars, and Verbal Error Spotting using clean visual diagrams.

---

## Core Technical Patterns (Logical Reasoning)

### 1. Syllogisms — Minimal Venn Diagram Rule
- **Rule:** Draw the **minimum overlapping Venn diagram** first. A definite conclusion is `TRUE` **only if it holds in ALL valid Venn diagrams**!
- **Either-Or Pair Rule:** Two false conclusions form **"Either 1 or 2 follows"** when: (a) Same subject & predicate, (b) One is positive + one is negative (`Some A are B` + `No A is B` or `All A are B` + `Some A are not B`).

### 2. Blood Relations & Direction Sense
- **Blood Relations:** Use vertical tree notation (`+` Male, `-` Female, `=` Spouse, `|` Child, `-` Sibling). Always decode from the **end of the sentence backward** (*"My father's only son..."*).
- **Direction Sense:** Track net `(dx, dy)` coordinates (`N=+y, S=-y, E=+x, W=-x`) + Pythagoras $\sqrt{dx^2 + dy^2}$ for shortest distance.

### 3. Number Series & Coding-Decoding
Check in this exact order when a series looks unfamiliar:
1. **First/Second Difference** (`+d1, +d2`) — solves 60% of series!
2. **Squares / Cubes $\pm$ offset** ($n^2 \pm 1$, $n^3 \pm n$).
3. **Multiply + Add** ($\times 2 + 1$, $\times 3 - 2$).
4. **Alternating Twin Series** (odd indices vs even indices).

### 4. Clocks & Calendars
- **Clock Angle:** $\theta = |30H - 5.5M|$ (take $360 - \theta$ if reflex $> 180^\circ$ needed).
- **Calendar Odd Days:** Normal year = **1 odd day** ($365 \bmod 7$), Leap year = **2 odd days**. Century odd days: `100 yrs = 5`, `200 = 3`, `300 = 1`, `400 = 0`. *(Leap year rule: divisible by 4, except centuries must be divisible by 400 — `1900` is NOT leap, `2000` IS!).*

### 5. Seating Arrangement (Linear / Circular)
- Start with the **most definite anchor** (*"A sits 2nd to left of B, facing center"*). Remember for **Facing Center**: Left = **Clockwise**, Right = **Counter-Clockwise**.

---

## Core Verbal Ability Patterns (Error Spotting & Para Jumbles)

1. **Subject-Verb Agreement:**
   - `Either/Neither/Each/Everyone` + singular verb (*"Each of the students **is**..."*).
   - `Neither A nor B` $\rightarrow$ verb matches **closer subject `B`**.
   - `A as well as B` $\rightarrow$ verb matches **first subject `A`**.
2. **Tense & Prepositions:** `Since` (point in time: `2022`) vs `For` (duration: `3 years`); `Between` (2 items) vs `Among` (3+ items); `Fewer` (countable) vs `Less` (uncountable).
3. **Para Jumbles:** Spot the **Opening Sentence** (introduces noun/topic cleanly, no `"However"`, `"Therefore"`, `"He/They"`), then lock **Mandatory Pairs** (Noun $\rightarrow$ Pronoun, Cause $\rightarrow$ Effect).

---

## 🎯 Timed Practice Drills

1. **Series:** Find next term: `3, 10, 29, 66, 127, ?`
2. **Clock:** Angle between hour and minute hands at `3:40`?
3. **Calendar:** If Jan 1, 2024 (leap year) was Monday, what day is Jan 1, 2025?
4. **Verbal Spot Error:** *"Neither the manager nor the developers (A) / was informed (B) / about the server outage. (C) / No error (D)"*

<details>
<summary>💡 Reveal Answers</summary>

1. Pattern $n^3 + 2$: $1^3+2=3,\; 2^3+2=10,\; 3^3+2=29,\; 4^3+2=66,\; 5^3+2=127 \implies 6^3+2 =$ **`218`**.
2. $|30(3) - 5.5(40)| = |90 - 220| =$ **`130°`**.
3. 2024 is a leap year and crosses Feb 29 $\implies +2$ odd days $\implies$ Monday $+ 2 =$ **`Wednesday`**.
4. **`(B)`** — `Neither A nor B` agrees with closer plural subject `developers` $\implies$ **"were informed"**.
</details>

---

## 🏆 Mastery Criteria

- [ ] Solve Number Series, Clock Angle, and Calendar Odd-Day questions in < 30 seconds.
- [ ] Apply Subject-Verb Agreement & Mandatory-Pair rules cleanly on Verbal MCQs.

---

## ➡️ Next Step

Move to **[Section 02: Pseudocode Drills](../02-Pseudocode-Drills/README.md)** to master hand-tracing code under OA pressure!

