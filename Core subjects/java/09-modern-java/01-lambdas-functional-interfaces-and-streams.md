# 01 — Lambdas, Functional Interfaces & Stream API

> Lambdas let you pass **behavior as data** concisely, while Streams let you process collections declaratively using **lazy pipelines** instead of verbose nested loops.

---

## 1. Functional Interfaces & Lambda Expressions

A **Functional Interface** has **exactly one abstract method** (`@FunctionalInterface`). A Lambda implements that single method inline!

| Core Interface (`java.util.function`) | Signature | Purpose | Example |
|---|---|---|---|
| **`Predicate<T>`** | `boolean test(T t)` | Condition / filtering | `s -> !s.isEmpty()` |
| **`Function<T, R>`** | `R apply(T t)` | Transformation | `String::length` |
| **`Consumer<T>`** | `void accept(T t)` | Side effect (no return) | `System.out::println` |
| **`Supplier<T>`** | `T get()` | Lazy value factory | `ArrayList::new` |

- **Effectively Final Rule:** Lambdas can read local variables from the enclosing method **only if they are `final` or never reassigned** (`effectively final`).
- **Method References (`Class::method`):** Shorthand when a lambda simply delegates directly to an existing method (`s -> s.toUpperCase()` $\rightarrow$ `String::toUpperCase`).

---

## 2. Stream API & Lazy Evaluation

```text
Collection ──► [ Intermediate Ops: LAZY! ] ──► [ Terminal Op: TRIGGERS EXECUTION! ]
                 filter(), map(), sorted(),        collect(), reduce(),
                 distinct(), limit()               forEach(), count(), findFirst()
```

### Why Lazy Evaluation Matters
```java
List<String> names = List.of("Alice", "Bob", "Ankit", "Charlie");
String firstA = names.stream()
    .filter(s -> s.startsWith("A"))
    .map(String::toUpperCase)
    .findFirst()
    .orElse("");
```
Because evaluation is **lazy & vertical (element-by-element)**, `"Alice"` matches `filter` $\rightarrow$ `map` $\rightarrow$ `findFirst()` and the stream **stops immediately**—it never even checks `"Bob"`, `"Ankit"`, or `"Charlie"`!

### Essential Operations
- **`filter(Predicate)`:** Keeps matching elements.
- **`map(Function)`:** Transforms each element 1-to-1 (`flatMap` flattens nested `List<List<T>>` into `Stream<T>`).
- **`reduce(identity, accumulator)`:** Folds elements into one summary (`nums.stream().reduce(0, Integer::sum)`).
- **`collect(Collectors...)`:** Materializes results (`toList()`, `toSet()`, `groupingBy(Order::category)`).

---

## 3. Common Mistakes

1. **Reusing a Stream:** A Stream can be consumed **only once**. Calling a second terminal op throws `IllegalStateException: stream has already been operated upon`.
2. **Expecting intermediate ops to run without a terminal op:** A stream ending in `.map(x -> ...)` with no `.toList()` or `.forEach()` does nothing.
3. **Mutating external state inside parallel streams:** Causes race conditions—keep stream lambdas pure and stateless.

---

## 🏆 Mastery Criteria

- [ ] Name the 4 core functional interfaces (`Predicate`, `Function`, `Consumer`, `Supplier`) and their method signatures.
- [ ] Explain lazy evaluation and why `findFirst()` short-circuits work.
- [ ] Write grouping, filtering, mapping, and summing pipelines cleanly using `Stream`.

---

**Next:** [02 — `Optional`, Date & Time API & Records](./02-optional-datetime-and-records.md)

