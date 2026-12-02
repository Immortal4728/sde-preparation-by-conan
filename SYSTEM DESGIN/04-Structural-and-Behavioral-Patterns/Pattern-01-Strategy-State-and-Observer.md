# Pattern 1: Strategy, State & Observer (The LLD Big 3)

> If you only master 3 patterns for Machine Coding rounds, make it these 3: **Strategy** (Pricing/Routing/Split), **State** (Vending Machine/ATM/Elevator), and **Observer** (Notifications/Pub-Sub/Stock Alerts).

---

## 🔍 Beginner Audit: Giant `switch` Statements & Tightly Coupled Alerts

- ❌ **Switch-Case Nightmare:** `if (state == IDLE) ... else if (state == HAS_MONEY) ...` repeated across 5 methods (`insertCoin`, `selectItem`, `dispense`, `refund`). Adding 1 new state means editing all 5 methods!
- ❌ **Tightly Coupled Events:** `OrderService` hardcodes `email.send()`, `sms.send()`, `analytics.track()`. Adding WhatsApp alerts forces editing `OrderService`!

---

## Core Technical Intuition — Strategy vs. State vs. Observer

```text
1. STRATEGY (Client chooses/swaps the algorithm):
   ParkingLot ──uses──► <<PricingStrategy>> ◄── HourlyPricing / FlatPricing / SurgePricing

2. STATE (Object transitions ITSELF between state objects):
   VendingMachine ──delegates to──► <<MachineState>>
     [IdleState] ──insertCoin()──► [HasMoneyState] ──dispense()──► [IdleState]

3. OBSERVER (Subject broadcasts events to 0..N Listeners):
   StockSubject ──notifies──► [ EmailObserver, MobilePushObserver, LogObserver ]
```

---

## ☕ Standard Java Code Templates

### 1. Strategy Pattern (Interchangeable Algorithms)
```java
public interface PricingStrategy {
    double calculateFee(long hours);
}

public class HourlyPricing implements PricingStrategy {
    public double calculateFee(long hours) { return hours * 20.0; }
}

public class WeekendSurgePricing implements PricingStrategy {
    public double calculateFee(long hours) { return hours * 35.0; }
}

public class TicketCheckout {
    private PricingStrategy strategy;
    public TicketCheckout(PricingStrategy strategy) { this.strategy = strategy; }
    public double checkout(long hours) { return strategy.calculateFee(hours); }
}
```

### 2. State Pattern (Clean State Machine — e.g. Vending Machine / Order)
```java
interface OrderState {
    void pay(OrderContext ctx);
    void ship(OrderContext ctx);
}

class PendingState implements OrderState {
    public void pay(OrderContext ctx)  { ctx.setState(new PaidState()); } // Valid transition!
    public void ship(OrderContext ctx) { throw new IllegalStateException("Must pay first!"); }
}

class PaidState implements OrderState {
    public void pay(OrderContext ctx)  { throw new IllegalStateException("Already paid!"); }
    public void ship(OrderContext ctx) { ctx.setState(new ShippedState()); }
}
```

### 3. Observer Pattern (Decoupled Pub-Sub)
```java
interface StockObserver { void onPriceDrop(String symbol, double price); }

class StockTracker {
    private final List<StockObserver> observers = new CopyOnWriteArrayList<>(); // Thread-safe!
    public void subscribe(StockObserver obs) { observers.add(obs); }
    public void updatePrice(String symbol, double price) {
        if (price < 100) observers.forEach(o -> o.onPriceDrop(symbol, price));
    }
}
```

---

## 🔍 Step-by-Step Trace Table (Strategy vs State)

They look **identical** in UML class diagrams (Context holds an Interface)! How are they different?

| Dimension | **Strategy** | **State** |
|-----------|--------------|-----------|
| **Who triggers the change?** | **The Caller / Client** injects the strategy (`new Checkout(new UpiStrategy())`) | **The State objects / Context** transition themselves automatically (`Idle` $\rightarrow$ `HasMoney` $\rightarrow$ `Dispense`) |
| **Do implementations know each other?** | **No!** `UpiStrategy` knows nothing about `CardStrategy` | **Yes!** `PendingState` explicitly creates `new PaidState()` |

---

## 💡 Conceptual Depth Progression

```text
if-else Switching & Hardcoded Listeners
        ↓
Strategy (Swap Algorithm via Composition)
        ↓
State (Encapsulate Per-State Behavior + Valid Transitions)
        ↓
Observer (1-to-Many Event Broadcast + Thread-Safe Listener List)
        ↓
UNLABELED RECOGNITION
```

---

## 🎯 Question Progression

1. **Must Master:** Implement a `ParkingLot` fee calculator using **Strategy Pattern** (Hourly vs Flat vs Weekend).
2. **Must Master:** Implement a **Vending Machine** (`Idle` $\rightarrow$ `HasMoney` $\rightarrow$ `Dispensing`) using **State Pattern**.
3. **Core:** Contrast **Strategy** vs **State** when both use `Context -> Interface` composition.
4. **Interview Hidden:** In Observer Pattern, what happens if an observer calls `unsubscribe()` inside its own `onNotify()` callback while `Subject` iterates over a plain `ArrayList`?
   - *Answer:* Throws **`ConcurrentModificationException`**! Use `CopyOnWriteArrayList` or iterate over a snapshot copy.

---

## 🏆 Mastery Criteria

- [ ] Code Strategy, State, and Observer cleanly in Java in < 10 minutes each.
- [ ] Explain the exact behavioral difference between Strategy and State.

---

## ➡️ Next Step

Move to **[Pattern 02: Decorator, Proxy, Adapter & Facade](./Pattern-02-Decorator-Proxy-Adapter-and-Facade.md)**!

