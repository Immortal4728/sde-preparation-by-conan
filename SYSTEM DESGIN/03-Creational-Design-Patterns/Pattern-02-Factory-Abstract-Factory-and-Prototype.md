# Pattern 2: Factory, Abstract Factory & Prototype

> Centralize object creation logic (**Factory**), build matching families of products (**Abstract Factory**), and clone expensive pre-built objects (**Prototype**).

---

## 🔍 Beginner Audit: `new` Scattered Everywhere

- ❌ **Scattered `new`:** 12 different classes write `if (type.equals("PDF")) new PdfExporter(); else if (type.equals("CSV")) new CsvExporter();`. Adding `"EXCEL"` means hunting through 12 files!
- ✅ **Factory:** One dedicated Factory encapsulates creation logic behind an Interface (`Exporter`), keeping callers 100% decoupled from concrete classes.

---

## Core Technical Intuition — Factory vs. Abstract Factory vs. Prototype

```text
1. FACTORY METHOD (1 Product Hierarchy):
   NotificationFactory.create("SMS") ──► returns <<Notification>> (Email / SMS / Push)

2. ABSTRACT FACTORY (Matching FAMILIES of Products):
   UIFactory (WinFactory / MacFactory) ──► creates matching (Button + Checkbox + Scrollbar)
   (Guarantees you NEVER accidentally mix a WindowsButton with a MacCheckbox!)

3. PROTOTYPE (Clone Existing Template):
   existingConfig.clone() ──► fast copy with minor tweaks (avoids heavy DB/network setup!)
```

---

## ☕ Standard Java Code Templates

### 1. Factory Pattern (Clean Map-Based Registry — Even Cleaner OCP!)
```java
public interface Notification { void send(String msg); }
class EmailNotification implements Notification { public void send(String msg) {} }
class SmsNotification   implements Notification { public void send(String msg) {} }

public class NotificationFactory {
    public static Notification create(String channel) {
        return switch (channel.toUpperCase()) {
            case "EMAIL" -> new EmailNotification();
            case "SMS"   -> new SmsNotification();
            default -> throw new IllegalArgumentException("Unknown channel: " + channel);
        };
    }
}
```

### 2. Abstract Factory (Family of Related Objects)
```java
interface Button { void render(); }
interface Checkbox { void render(); }

interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

class MacFactory implements GUIFactory {
    public Button createButton()     { return new MacButton(); }
    public Checkbox createCheckbox() { return new MacCheckbox(); }
}
```

### 3. Prototype (Deep Cloning via Copy Constructor / Interface)
```java
interface Prototype<T> { T copy(); }

class Enemy implements Prototype<Enemy> {
    private final String spriteMesh; // Expensive to load!
    private int x, y;

    public Enemy(String spriteMesh, int x, int y) {
        this.spriteMesh = spriteMesh; this.x = x; this.y = y;
    }
    public Enemy copy() {
        return new Enemy(this.spriteMesh, this.x, this.y); // Safe deep copy!
    }
}
```

---

## 🛑 Important Pattern Boundaries

| Pattern | Use When | Contrast With |
|---------|----------|---------------|
| **Factory Method** | Creating **1 type** of object based on input/config | **Strategy:** Factory *creates* objects; Strategy *executes interchangeable behavior*! |
| **Abstract Factory** | Must enforce **compatibility across multiple related products** (UI theme, DB Driver + Connection + Command) | **Builder:** Abstract Factory creates *families of products*; Builder constructs *1 complex object step-by-step*. |
| **Prototype** | Initialization from scratch is expensive (DB/file/3D mesh load) | Watch out for **Shallow Copy** bugs—prefer a `copy()` method / copy constructor over Java's broken `Cloneable`! |

---

## 🎯 Question Progression

1. **Foundation:** Contrast **Simple Factory / Factory Method** vs **Abstract Factory** with a concrete example.
2. **Core:** In LLD interviews (e.g., Splitwise `SplitFactory` or Parking Lot `VehicleFactory`), how does Factory + Strategy work together?
3. **Core:** Why is Java's `Cloneable` interface considered broken in modern Java, and how should you implement **Prototype** instead? *(Use a `copy()` interface or Copy Constructor for type-safe deep copying!).*

---

## 🏆 Mastery Criteria

- [ ] Implement Factory Method, Abstract Factory, and clean Copy-Constructor Prototype.
- [ ] Explain Factory vs Abstract Factory vs Builder cleanly.

---

## ➡️ Next Step

Move to **[Section 04: Structural & Behavioral Patterns](../04-Structural-and-Behavioral-Patterns/README.md)**!

