# Pattern 2: Stateful Machines & Schedulers (Vending Machine, Elevator, ATM)

> Whenever a system transitions strictly through discrete phases (**Idle $\rightarrow$ Active $\rightarrow$ Dispensing**) or dispatches continuous requests (**Elevator, Meeting Scheduler**), reach for **State Pattern + Scheduling Strategy**.

---

## Core Technical Intuition

### Deep-Dive 1: Design Vending Machine
- **Core Entities:** `VendingMachine`, `Inventory`, `ItemShelf(code, item, quantity)`, `Coin` (enum), `VendingState`.
- **State Machine:**
  ```text
  [ IdleState ] ──insertCoin()──► [ HasMoneyState ] ──selectProduct()──► [ DispenseState ] ──► [ IdleState ]
                                         │
                                    cancel/refund() ──► [ IdleState ]
  ```
- **Why State Pattern shines here:** Calling `dispense()` while in `IdleState` or `insertCoin()` while in `DispenseState` is cleanly rejected inside that state class—zero scattered `if (status == ...)` checks!

### Deep-Dive 2: Design Elevator System
- **Core Entities:** `ElevatorController`, `ElevatorCar(id, currentFloor, Direction, ElevatorState)`, `InternalButton`, `ExternalButton(floor, Direction)`, `Display`.
- **Key Patterns:**
  - **Strategy:** `ElevatorSelectionStrategy` (Odd/Even floors, Least-Load, **LOOK Algorithm** — keep moving in current direction servicing all requests on the way before reversing!).
  - **Observer:** Floor/Car displays subscribe to `ElevatorCar` floor updates.
- **LOOK Scheduling Rule:** An elevator moving `UP` at Floor 4 accepts an `UP` request at Floor 6 immediately, while ignoring a `DOWN` request at Floor 2 until it finishes its `UP` sweep!

### Deep-Dive 3: Design ATM Machine & Meeting Scheduler
- **ATM:** **State Pattern** (`Idle` $\rightarrow$ `HasCard` $\rightarrow$ `Authenticated` $\rightarrow$ `SelectOp` $\rightarrow$ `Withdraw`) + **Chain of Responsibility** (`2000Handler -> 500Handler -> 100Handler`) to dispense minimum notes and validate sufficient denominations!
- **Meeting Scheduler:** Entities `MeetingRoom`, `Calendar`, `TimeInterval(start, end)`, `Meeting`. Store room intervals sorted (`TreeMap` / interval tree) to check overlap (`start < existing.end && end > existing.start`) in $O(\log N)$ + notify participants via **Observer**!

---

## 🎯 Question Progression

1. **Must Master:** Code **Vending Machine** with `Idle`, `HasMoney`, and `Dispense` states (handling insufficient balance & out-of-stock cleanly).
2. **Core:** Explain the **LOOK** elevator dispatch strategy and why naive FCFS causes huge elevator thrashing.
3. **Core:** Combine **State** + **Chain of Responsibility** to design an **ATM Cash Withdrawal** system.

---

## 🏆 Mastery Criteria

- [ ] Implement a clean State Machine without `if-else` enum spaghetti.
- [ ] Explain Elevator LOOK algorithm and $O(\log N)$ interval overlap detection for Meeting Scheduler.

---

## ➡️ Next Step

Move to **[Pattern 03: Concurrency, Caches & Rate Limiting](./Pattern-03-Concurrency-Cache-and-Rate-Limiting.md)**!

