# 🎯 Exercises 06 — Java Collections Framework

> Solve before checking [Collections Solutions](./solutions/06-collections-solutions.md).

---

## Challenge 1 — `ArrayList.remove()` Overload Bug
Predict the exact output:
```java
List<Integer> list = new ArrayList<>();
list.add(10);
list.add(2);
list.add(1);
list.remove(1);
System.out.println(list);
```

## Challenge 2 — `TreeMap` & `HashMap` `null` Rules
Which lines throw a `NullPointerException`?
```java
Map<String, Integer> hash = new HashMap<>();
hash.put(null, 1);         // Line 1
hash.put("a", null);       // Line 2

Map<String, Integer> tree = new TreeMap<>();
tree.put("a", null);       // Line 3
tree.put(null, 1);         // Line 4
```

## Challenge 3 — Blank-Editor Implementation: Multi-Field `Comparator` + `HashMap` Frequency
Given `List<Order>` where `Order(String category, int amount, long timestamp)`:
1. Group total `amount` per `category` using `Map<String, Long>` (`merge` or `getOrDefault`).
2. Sort a list of `Order`s by **`amount` descending**, breaking ties by **`timestamp` ascending**, safely without overflow.

## Challenge 4 — Blank-Editor Implementation: Build a Minimal `MyHashMap` (Separate Chaining)
Without using `java.util.HashMap`, write a simplified `MyHashMap` supporting `put(int key, int value)`, `get(int key)`, and `remove(int key)` using an array of linked nodes + modulo bucket indexing.

