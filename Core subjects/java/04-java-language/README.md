# 🧩 Module 04: Important Java Language Concepts

> Master the exact Java mechanisms that power the Collections Framework and show up constantly in debugging and interviews: **Wrappers & Integer Caching, `equals()` + `hashCode()`, `final`, `enum`, Nested Classes, and Generics + Type Erasure.**

---

## 🗺️ Module Structure

| Document | Core Focus | Key Question Answered |
|---|---|---|
| [01 — Wrappers, Autoboxing & Object Equality](./01-wrappers-autoboxing-and-object-equality.md) | Wrappers, Integer cache `-128..127`, `==` vs `.equals()`, `equals()`/`hashCode()` contract | *"Why is `Integer.valueOf(100) == Integer.valueOf(100)` true, while `200 == 200` is false?"* |
| [02 — `final`, `instanceof`, `enum` & Nested Classes](./02-final-instanceof-enums-and-nested-classes.md) | `final` variable/method/class, `instanceof`, `enum`, `static` vs non-static nested classes | *"Why can a non-static inner class silently leak an entire outer object?"* |
| [03 — Generics, Type Erasure & Annotations](./03-generics-type-erasure-and-annotations.md) | Generic classes/methods, bounded types, PECS wildcards, Type Erasure, Annotations | *"Why can't you write `new T()` or `List<int>` in Java?"* |

---

## 🧪 Hands-On Practice

- **Debugging Experiments:** [Debugging Lab 04 — Language Concepts](../debugging-lab/04-java-language-experiments.md)
- **Blank-Editor Challenges:** [Exercises 04 — Language Challenges](../exercises/04-java-language-challenges.md)

---

## 🏆 Module Mastery Checklist

- [ ] Explain why `Integer` unboxing `null` throws `NullPointerException` and predict `-128..127` wrapper cache behavior.
- [ ] Implement `equals()` and `hashCode()` cleanly using `Objects.equals` / `Objects.hash` and explain the contract.
- [ ] Explain `final` immutability limits, `enum` methods/fields, and static nested vs inner class memory retention.
- [ ] Use Generics with `? extends` / `? super` and explain Type Erasure limitations.

