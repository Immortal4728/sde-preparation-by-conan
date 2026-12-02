# 🔍 Pseudocode Drills — Patterns & Hand-Tracing

> Pseudocode MCQs (Infosys, Capgemini, Accenture, TCS) intentionally hide **bitwise flips, short-circuit skips, post-increment traps, static scope retention, and recursion trees** inside 10 lines of code.

---

## 📖 Hand-Tracing Golden Rules (Read First!)

1. **Draw a Variable Trace Table on scratch paper** (`i | j | a | b | out`) — never hold 4 changing variables in your head!
2. **Watch `&&` and `||` Short-Circuiting:** If left side of `&&` is false (or `0`), the right side (`++b`!) **never executes**!
3. **Bitwise vs Logical:** `&` (bitwise) evaluates BOTH sides and works bit-by-bit; `&&` (logical) short-circuits and checks truthiness (`!= 0`).
4. **Static / Global vs Local Variables:** In recursion, `static` variables keep updating across ALL calls instead of resetting per stack frame!

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: Bitwise Operators & Precedence](./Pattern-01-Bitwise-Operators-and-Precedence.md) | `& | ^ ~ << >>`, short-circuiting, pre/post increment, precedence traps | *"How do I evaluate tricky bitwise & short-circuit expressions accurately in 30 seconds?"* |
| [Pattern 02: Loops, Recursion & Scope Tracing](./Pattern-02-Loops-Recursion-and-Scope-Tracing.md) | Nested loops, `continue`/`break`, recursion call trees, `static` scope, array/string mutations | *"How do I trace recursive call trees and tricky loop conditions without losing track?"* |

