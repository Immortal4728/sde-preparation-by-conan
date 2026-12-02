# Pattern 1: Singleton & Builder

> Master the #1 most-asked Creational interview pattern (**Thread-Safe Singleton**) and the pattern behind clean immutable configuration (**Builder**).

---

## 🔍 Beginner Audit: Why Naive Singleton Fails Under Concurrency

```java
// ❌ BROKEN UNDER 2 THREADS:
if (instance == null) {          // Thread A & Thread B BOTH enter here at t=0!
    instance = new AppConfig();  // Creates TWO separate instances!
}
```
And why naive constructors fail with optional parameters:
```java
// ❌ TELESCOPING CONSTRUCTOR (Unreadable & error-prone!):
new HttpRequest("https://api.com", "POST", null, 5000, true, false, null);
```

---

## Core Technical Intuition — Singleton Variants & Fluent Builder

Core mental model:

> **"Singleton guarantees 1 shared global gatekeeper (Lock + `volatile` or ClassLoader guarantee). Builder separates step-by-step configuration from final immutable construction."**

---

## ☕ Standard Java Code Templates

### 1. Thread-Safe Singleton (Double-Checked Locking + `volatile`)
```java
public class Logger {
    // 'volatile' prevents CPU instruction reordering (returning a half-constructed object!)
    private static volatile Logger instance;

    private Logger() {} // Private constructor blocks external 'new'

    public static Logger getInstance() {
        if (instance == null) {                 // Check 1: Fast path (no lock overhead!)
            synchronized (Logger.class) {
                if (instance == null) {         // Check 2: Safe inside critical section
                    instance = new Logger();
                }
            }
        }
        return instance;
    }
}
```

### 2. Cleaner Modern Alternatives (Bill Pugh & Enum)
```java
// Bill Pugh Holder (Lazy + 100% thread-safe via JVM ClassLoader guarantee!)
public class ConfigManager {
    private ConfigManager() {}
    private static class Holder {
        private static final ConfigManager INSTANCE = new ConfigManager();
    }
    public static ConfigManager getInstance() { return Holder.INSTANCE; }
}

// Enum Singleton (Effective Java gold standard: immune to Reflection & Serialization!)
public enum DatabasePool {
    INSTANCE;
    public void query(String sql) { /* ... */ }
}
```

### 3. Builder Pattern (Producing an Immutable Object)
```java
public final class HttpRequest {
    private final String url;       // Required
    private final int timeoutMs;    // Optional
    private final boolean retry;    // Optional

    private HttpRequest(Builder b) {
        this.url = b.url;
        this.timeoutMs = b.timeoutMs;
        this.retry = b.retry;
    }

    public static class Builder {
        private final String url;
        private int timeoutMs = 3000;
        private boolean retry = false;

        public Builder(String url) { this.url = url; }
        public Builder timeoutMs(int ms) { this.timeoutMs = ms; return this; }
        public Builder retry(boolean r)  { this.retry = r; return this; }
        public HttpRequest build() {
            if (timeoutMs <= 0) throw new IllegalArgumentException("Invalid timeout");
            return new HttpRequest(this);
        }
    }
}
```

---

## 🔍 Step-by-Step Trace: Why `volatile` Is Mandatory in Double-Checked Locking!

`instance = new Logger()` compiles into 3 CPU micro-steps:
1. Allocate memory (`0x5000`).
2. Run `Logger()` constructor (initialize fields).
3. Assign `instance = 0x5000`.

Without **`volatile`**, the CPU/JIT can **reorder Steps 2 and 3** (`1 -> 3 -> 2`)!
If Thread B hits Check 1 (`if (instance == null)`) right after Step 3—before Step 2 finishes—Thread B sees `instance != null` and uses a **half-constructed broken object**! `volatile` inserts a memory barrier forbidding that reordering.

---

## 💡 Conceptual Depth Progression

```text
Naive Singleton (Race Condition)
        ↓
synchronized Method (Thread-safe, Slow on every call)
        ↓
Double-Checked Locking + volatile (Memory reordering fix)
        ↓
Bill Pugh Holder & Enum Singleton (Reflection/Serialization proof)
        ↓
Builder Pattern (Fluent API + Immutability + Validation in build())
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Pattern | When to Use | When to Avoid |
|---------|-------------|---------------|
| **Singleton** | Shared stateless/resource managers (`Logger`, `ParkingLot` root, `Config`) | Don't turn everything into Singletons—global mutable state hides dependencies and hurts unit testing (prefer Spring DI singleton scope!). |
| **Builder** | 4+ fields, optional defaults, or immutable validation needed before creation | Simple 2-field POJOs (`Point(x, y)`)—overkill! |

---

## 🎯 Question Progression

1. **Must Master:** Code **Double-Checked Locking Singleton** and explain why **both** `if (instance == null)` checks and `volatile` are required.
2. **Core:** How can Reflection (`setAccessible(true)`) or Deserialization (`readResolve()`) break a normal Singleton, and why is **`enum Singleton`** immune?
3. **Core:** Implement a `User` or `Pizza` **Builder** where `build()` validates required invariants before constructing an immutable object.

---

## 🏆 Mastery Criteria

- [ ] Write Thread-Safe Singleton cleanly (DCL + Bill Pugh + Enum) and explain instruction reordering.
- [ ] Implement Fluent Builder producing an immutable validated object.

---

## ➡️ Next Step

Move to **[Pattern 02: Factory, Abstract Factory & Prototype](./Pattern-02-Factory-Abstract-Factory-and-Prototype.md)**!

