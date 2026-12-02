# 🎯 Exercises 04 — Java Language Concepts

> Solve before checking [Language Concepts Solutions](./solutions/04-java-language-solutions.md).

---

## Challenge 1 — Output Prediction (`Integer` & `equals`)
Predict exact output:
```java
Integer x = 100;
Integer y = 100;
Integer p = 1000;
Integer q = 1000;
int r = 1000;
System.out.println((x == y) + " " + (p == q) + " " + (p == r));
```

## Challenge 2 — Wildcards (PECS) Compile Check
Which lines fail to compile, and why?
```java
List<Integer> ints = List.of(1, 2, 3);
List<? extends Number> producer = ints;
Number n = producer.get(0); // Line 1
producer.add(4);            // Line 2

List<Number> nums = new ArrayList<>();
List<? super Integer> consumer = nums;
consumer.add(4);            // Line 3
Integer val = consumer.get(0); // Line 4
```

## Challenge 3 — Blank-Editor Implementation: Safe `Pair<K, V>` Value Object
Write a generic immutable `final class Pair<K, V>` that:
- Stores `private final K first; private final V second;`
- Properly overrides `equals(Object)`, `hashCode()`, and `toString()` so `Pair<String, Integer>` works reliably as a `HashMap` key (even if `first` or `second` is `null`!).

