# Pattern 3: Concurrency, Caches & Rate Limiting (LRU/LFU, Rate Limiter, Logger, Pub-Sub)

> High-frequency Tier-1 LLD rounds! Master combining **O(1) Data Structures + Thread Safety + Design Patterns**.

---

## Core Technical Intuition

### Deep-Dive 1: Design Thread-Safe LRU Cache ($O(1)$ `get` & `put`)
- **Data Structures:** `HashMap<K, Node<K,V>>` (instant $O(1)$ lookup) + **Doubly Linked List** with dummy `head` & `tail` (instant $O(1)$ unlink & move-to-front!).
- **Concurrency:** Wrap with `ReentrantReadWriteLock` (or `synchronized`). *Note:* `get()` mutates order in LRU (moves node to front), so even `get()` needs a write lock (unlike `LFU` or pure read caches)!

```java
class LRUCache<K, V> {
    private static class Node<K, V> {
        K key; V val; Node<K, V> prev, next;
        Node(K k, V v) { key = k; val = v; }
    }
    private final int capacity;
    private final Map<K, Node<K, V>> map = new HashMap<>();
    private final Node<K, V> head = new Node<>(null, null), tail = new Node<>(null, null);

    public LRUCache(int capacity) {
        this.capacity = capacity;
        head.next = tail; tail.prev = head;
    }

    public synchronized V get(K key) {
        Node<K, V> node = map.get(key);
        if (node == null) return null;
        remove(node); addFirst(node);
        return node.val;
    }

    public synchronized void put(K key, V val) {
        if (map.containsKey(key)) {
            Node<K, V> node = map.get(key);
            node.val = val;
            remove(node); addFirst(node);
        } else {
            if (map.size() == capacity) {
                Node<K, V> lru = tail.prev;
                remove(lru); map.remove(lru.key);
            }
            Node<K, V> fresh = new Node<>(key, val);
            addFirst(fresh); map.put(key, fresh);
        }
    }
    private void remove(Node<K, V> n) { n.prev.next = n.next; n.next.prev = n.prev; }
    private void addFirst(Node<K, V> n) {
        n.next = head.next; n.prev = head;
        head.next.prev = n; head.next = n;
    }
}
```

### Deep-Dive 2: Design Rate Limiter (Token Bucket & Sliding Window)
- **Algorithms (Strategy Pattern):**
  - **Token Bucket:** Bucket holds `maxTokens`, refills at `refillRate/sec` lazily on each request (`tokens = min(max, tokens + elapsed * rate)`). Allows short bursts!
  - **Sliding Window Log:** Store request timestamps in a `Deque<Long>` per user; evict timestamps `< now - windowMs`; check `deque.size() < limit`. Exact, zero boundary spike!
- **Concurrency:** Store `ConcurrentHashMap<String, UserBucket>` and synchronize **per user bucket** (`synchronized (bucket)`), never globally!

### Deep-Dive 3: Logging Framework, Pub-Sub & In-Memory File System
- **Logging Framework:** **Singleton** (`Logger`) + **Chain of Responsibility** (`Debug -> Info -> Error` level handlers) + **Observer** (`ConsoleAppender`, `FileAppender`).
- **Pub-Sub Messaging System:** `Broker` holds `Map<Topic, Set<Subscriber>>` + per-topic `BlockingQueue` + worker `ExecutorService` threads delivering asynchronously to subscribers (**Observer + Producer-Consumer**).
- **In-Memory File System:** **Composite Pattern** (`abstract class Node` $\rightarrow$ `File` [content] and `Directory` [`Map<String, Node> children`]).

---

## 🎯 Question Progression

1. **Must Master:** Implement **LRU Cache** from scratch using `HashMap` + Doubly Linked List (never just `LinkedHashMap` in interviews unless asked!).
2. **Must Master:** Implement **Token Bucket Rate Limiter** thread-safely per `userId` with lazy refill (no background timer thread needed!).
3. **Core:** Design an **Async Logging Framework** (levels + multiple output sinks) and **In-Memory File System** (`mkdir`, `ls`, `addContentToFile`).

---

## 🏆 Mastery Criteria

- [ ] Code `HashMap + Doubly Linked List` LRU Cache bug-free in 15 minutes.
- [ ] Explain Token Bucket lazy refill math and per-user lock striping in Rate Limiter.

---

## ➡️ Next Step

Move to **[Pattern 04: Games & Graph Ledgers](./Pattern-04-Games-and-Graph-Ledgers.md)**!

