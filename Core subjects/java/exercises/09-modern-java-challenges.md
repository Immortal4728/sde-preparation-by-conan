# 🎯 Exercises 09 — Modern Java Features

> Solve before checking [Modern Java Solutions](./solutions/09-modern-java-solutions.md).

---

## Challenge 1 — Stream Pipeline Practice
Given `record Txn(String user, String category, int amount)`:
1. Compute the **total amount spent per `category`** for transactions with `amount > 100`, using a single Stream pipeline (`filter` + `Collectors.groupingBy` + `summingInt`).
2. Find the top 3 unique `user` names sorted alphabetically using Streams.

## Challenge 2 — Immutable Record Guard
Write a `record Batch(String id, List<String> items)` that cannot be mutated even if the caller modifies the `List` they passed into `new Batch(...)`!

