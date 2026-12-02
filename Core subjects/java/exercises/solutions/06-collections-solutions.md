# ✅ Solutions & Reasoning — 06 Collections Framework

---

## Challenge 1
- **Output:** **`[10, 1]`**
- **Reasoning:** `list.remove(1)` resolves to `List.remove(int index)` (removing index `1`, which is `2`), NOT `remove(Object)`! To remove the integer value `1`, pass `Integer.valueOf(1)`.

## Challenge 2
- **Lines 1, 2, 3 succeed; Line 4 throws `NullPointerException`!**
- **Reasoning:** `HashMap` allows 1 `null` key and any number of `null` values. `TreeMap` allows `null` *values*, **but rejects `null` keys** because it must compare keys (`key.compareTo(...)`) to navigate the Red-Black Tree!

## Challenge 3 — Reference Solution
```java
Map<String, Long> totals = new HashMap<>();
for (Order o : orders) {
    totals.merge(o.category(), (long) o.amount(), Long::sum);
}

orders.sort((a, b) -> {
    int cmp = Integer.compare(b.amount(), a.amount()); // Descending amount
    return cmp != 0 ? cmp : Long.compare(a.timestamp(), b.timestamp()); // Ascending timestamp
});
```

## Challenge 4 — Minimal `MyHashMap`
```java
class MyHashMap {
    private static class Node {
        int key, val; Node next;
        Node(int k, int v, Node n) { key = k; val = v; next = n; }
    }
    private final Node[] buckets = new Node[1009];

    private int idx(int key) { return Math.floorMod(key, buckets.length); }

    public void put(int key, int val) {
        int i = idx(key);
        for (Node cur = buckets[i]; cur != null; cur = cur.next) {
            if (cur.key == key) { cur.val = val; return; }
        }
        buckets[i] = new Node(key, val, buckets[i]);
    }

    public int get(int key) {
        for (Node cur = buckets[idx(key)]; cur != null; cur = cur.next) {
            if (cur.key == key) return cur.val;
        }
        return -1;
    }
}
```

