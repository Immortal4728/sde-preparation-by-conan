# ✅ Solutions & Reasoning — 09 Modern Java

---

## Challenge 1
```java
Map<String, Integer> byCategory = txns.stream()
    .filter(t -> t.amount() > 100)
    .collect(Collectors.groupingBy(Txn::category, Collectors.summingInt(Txn::amount)));

List<String> topUsers = txns.stream()
    .map(Txn::user)
    .distinct()
    .sorted()
    .limit(3)
    .toList();
```

## Challenge 2
```java
public record Batch(String id, List<String> items) {
    public Batch {
        items = List.copyOf(items); // Creates unmodifiable defensive snapshot!
    }
}
```

