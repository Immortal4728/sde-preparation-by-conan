# ✨ Module 09: Modern Java Features

> Write clean, expressive modern Java without drowning in version-by-version trivia—focusing strictly on **Lambdas, Functional Interfaces, Streams (`map`/`filter`/`reduce`/`collect`), `Optional`, `java.time`, and `record`s.**

---

## 🗺️ Module Structure

| Document | Core Focus | Key Question Answered |
|---|---|---|
| [01 — Lambdas, Functional Interfaces & Stream API](./01-lambdas-functional-interfaces-and-streams.md) | `@FunctionalInterface`, method refs, `map`/`filter`/`reduce`/`collect`, **lazy evaluation** | *"Why does a Stream pipeline with `.filter()` and `.map()` do zero work without a terminal operation?"* |
| [02 — `Optional`, `java.time` & `record`s](./02-optional-datetime-and-records.md) | Safe `Optional` usage (`orElse` vs `orElseGet`), `LocalDate`/`Instant`, immutable `record`s | *"Why is `optional.orElse(expensiveCall())` a hidden performance bug?"* |

---

## 🧪 Hands-On Practice

- **Debugging Experiments:** [Debugging Lab 09 — Modern Java](../debugging-lab/09-modern-java-experiments.md)
- **Blank-Editor Challenges:** [Exercises 09 — Modern Java](../exercises/09-modern-java-challenges.md)

---

## 🏆 Module Mastery Checklist

- [ ] Use `Predicate`, `Function`, `Consumer`, `Supplier` and method references cleanly.
- [ ] Explain intermediate (lazy) vs terminal Stream operations and implement `filter`/`map`/`reduce`/`collect`.
- [ ] Avoid `Optional.get()` and `orElse(heavyMethod())` traps.
- [ ] Explain why `record`s eliminate DTO boilerplate and enforce shallow immutability.

