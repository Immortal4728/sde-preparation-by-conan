# Pattern 2: Decorator, Proxy, Adapter & Facade

> All 4 are Structural wrappers—interviewers love asking **"What is the difference between Decorator, Proxy, and Adapter?"** Know the exact intent of each.

---

## Core Technical Intuition — Same Wrapper Shape, 4 Different Intents

```text
1. ADAPTER   : Converts Incompatible Interface A  ──► Expected Interface B (Translates!)
2. DECORATOR : Wraps Same Interface A ──► Adds stacked dynamic features (Pizza + Cheese + Olives!)
3. PROXY     : Wraps Same Interface A ──► Controls access / Caching / Auth / Lazy Loading!
4. FACADE    : Wraps 5 messy subsystem classes ──► Exposes 1 clean method (`placeOrder()`)!
```

| Pattern | Implements Same Interface as Wrapped Object? | Key Intent | Real Java / System Example |
|---------|:--------------------------------------------:|------------|----------------------------|
| **Adapter** | **No** (Converts Old $\rightarrow$ New) | Compatibility bridge | Legacy `XmlGateway` adapted into `JsonPaymentProcessor` |
| **Decorator** | **Yes** (Recursive stacking!) | Add responsibilities dynamically without subclass explosion | `new BufferedReader(new InputStreamReader(System.in))` / Coffee Shop |
| **Proxy** | **Yes** | Gatekeeping, Rate-limiting, Caching, Logging, Lazy Init | Spring `@Transactional` / `@Cacheable` dynamic proxies, Nginx reverse proxy |
| **Facade** | **No** | Simplicity over complex subsystem | `HomeTheaterFacade.watchMovie()` (dims lights + turns on projector + sets audio) |

*(Quick mentions: **Composite** = Tree where Leaf & Folder share 1 interface like In-Memory File System; **Flyweight** = Share heavy immutable state like `String` Pool or Chess Piece icons; **Bridge** = Separate abstraction from implementation so both vary independently).*

---

## ☕ Standard Java Code Templates

### 1. Decorator Pattern (Dynamic Stacking)
```java
interface Coffee { double cost(); String desc(); }

class Espresso implements Coffee {
    public double cost() { return 100; }
    public String desc() { return "Espresso"; }
}

abstract class CoffeeDecorator implements Coffee {
    protected final Coffee wrapped;
    CoffeeDecorator(Coffee c) { this.wrapped = c; }
}

class MilkDecorator extends CoffeeDecorator {
    MilkDecorator(Coffee c) { super(c); }
    public double cost() { return wrapped.cost() + 30; }
    public String desc() { return wrapped.desc() + " + Milk"; }
}
// Usage: Coffee c = new MilkDecorator(new MilkDecorator(new Espresso())); // Double milk!
```

### 2. Proxy Pattern (Access Control / Caching)
```java
interface VideoService { byte[] fetchVideo(String id); }

class CachedVideoProxy implements VideoService {
    private final VideoService realService;
    private final Map<String, byte[]> cache = new ConcurrentHashMap<>();

    CachedVideoProxy(VideoService real) { this.realService = real; }

    public byte[] fetchVideo(String id) {
        return cache.computeIfAbsent(id, realService::fetchVideo); // Gatekeeps real DB/network!
    }
}
```

---

## 🎯 Question Progression

1. **Must Master:** Contrast **Adapter vs Decorator vs Proxy** with concrete code examples.
2. **Core:** Design a Pizza / Coffee billing system with arbitrary stackable toppings using **Decorator**.
3. **Core:** How does Spring Boot use the **Proxy Pattern** behind `@Transactional` and `@Cacheable`? *(Creates a runtime proxy subclass wrapping your Service to open/commit DB transactions or check Redis before calling your method!).*

---

## 🏆 Mastery Criteria

- [ ] Contrast Adapter, Decorator, Proxy, and Facade cleanly by intent.
- [ ] Implement Decorator stacking and a Caching/Auth Proxy from scratch.

---

## ➡️ Next Step

Move to **[Pattern 03: Command, Chain of Responsibility & Template](./Pattern-03-Command-Chain-of-Responsibility-and-Template.md)**!

