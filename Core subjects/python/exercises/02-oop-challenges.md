# 🎯 Exercises 02 & 03 — OOP & Memory

> Solve before checking [OOP Solutions](./solutions/02-oop-solutions.md) and [Memory Solutions](./solutions/03-memory-solutions.md).

## OOP Challenges
1. Predict `D.__mro__` and output when `A` defines `f() -> "A"`, `B(A)` defines `f() -> "B" + super().f()`, `C(A)` defines `f() -> "C" + super().f()`, and `D(B, C)` calls `D().f()`.
2. Write a `@dataclass(frozen=True)` `Money(amount_cents: int, currency: str)` with validation rejecting negative amounts.

## Memory Challenges
1. Why can `a = []; a.append(a)` still be freed after `del a` even though `a`'s reference count stays `1`?
2. Write a safe $R \times C$ DP grid initializer in Python without shallow-row aliasing.

