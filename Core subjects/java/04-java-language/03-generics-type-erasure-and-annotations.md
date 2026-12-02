# 03 — Generics, Type Erasure & Basic Annotations

> Generics move type bugs from **runtime (`ClassCastException`)** to **compile time**. Understanding **Type Erasure** and **PECS wildcards** explains every weird generic error in Java.

---

## 1. Why Generics Exist

Before Java 5, collections held raw `Object`:
```java
List raw = new ArrayList();
raw.add("hello");
raw.add(42); // Compiles silently!
String s = (String) raw.get(1); // 💥 Runtime ClassCastException!
```
With Generics (`List<String>`), the compiler enforces type safety at compile time and removes manual casts!

---

## 2. Generic Classes, Methods & Bounded Types

```java
// Generic class
public class Box<T> {
    private T value;
    public void set(T value) { this.value = value; }
    public T get() { return value; }
}

// Generic method with upper bound
public static <T extends Comparable<T>> T max(T a, T b) {
    return a.compareTo(b) >= 0 ? a : b;
}
```

### Wildcards (`?`) & PECS (**P**roducer **`extends`**, **C**onsumer **`super`**)
Arrays are **covariant** (`Integer[]` is a `Number[]` — causing runtime `ArrayStoreException` if you put a `Double` in it!).
Generics are **invariant** (`List<Integer>` is **NOT** a `List<Number>`!) to keep type safety!

| Wildcard | Meaning | What You Can Do Safely |
|---|---|---|
| `List<?>` | Unknown type | Read as `Object`; cannot add (except `null`) |
| `List<? extends Number>` | **Producer** (`List<Integer>`, `List<Double>`) | **Read** `Number`s safely; **cannot `.add()`** (compiler doesn't know which subtype!) |
| `List<? super Integer>` | **Consumer** (`List<Integer>`, `List<Number>`, `List<Object>`) | **Write/Add** `Integer` safely; reading returns `Object` |

---

## 3. Type Erasure (Why Java Generics Behave Strangely)

Java added Generics while keeping backwards compatibility with pre-Java 5 `.class` bytecode. So the compiler enforces generic checks **only at compile time**, then **erases** type parameters (`T` $\rightarrow$ `Object`, or `<T extends Number>` $\rightarrow$ `Number`) and inserts casts in bytecode!

### 4 Direct Consequences of Type Erasure
1. **No primitives in Generics:** Must write `List<Integer>`, never `List<int>` (erases to `Object`, and `int` is not an `Object`).
2. **Cannot instantiate `new T()`:** At runtime `T` is erased to `Object` (pass `Class<T>` or `Supplier<T>` factory instead).
3. **Cannot check `if (obj instanceof List<String>)`:** At runtime it is just a raw `List`.
4. **Cannot create generic arrays (`new T[10]`):** Arrays track runtime element types; erased `T[]` cannot verify stores!

---

## 4. Basic Annotations & Their Purpose

Annotations attach metadata to classes, methods, or fields for the compiler, build tools, or runtime frameworks (like Spring/JUnit):
- **`@Override`:** Compiler error if method doesn't actually override a parent/interface method (prevents silent overload bugs!).
- **`@FunctionalInterface`:** Compiler error if interface has $\ne 1$ abstract method.
- **`@Deprecated`:** Marks APIs scheduled for removal with compiler warnings.
- **`@SuppressWarnings("unchecked")`:** Silences specific verified compiler warnings locally.

---

## 🏆 Mastery Criteria

- [ ] Explain why `List<Integer>` is not a subtype of `List<Number>`.
- [ ] Apply `? extends T` vs `? super T` (PECS) cleanly on reading vs writing methods.
- [ ] List 4 consequences of Java Type Erasure (`List<int>`, `new T()`, `instanceof`, `new T[]`).

---

**Next:** [Module 05 — Exception Handling](../05-exception-handling/README.md)

