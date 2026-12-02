# Pattern 1: Resource Booking & Allocation (Parking Lot, BookMyShow, Lockers)

> Every booking/allocation LLD (**Parking Lot, BookMyShow, Hotel, Car Rental, Amazon Locker**) shares the exact same skeleton: **Inventory Units + Search/Allocation Strategy + Concurrency Lock + Pricing/Ticket.**

---

## 🔍 Beginner Audit: Why Naive Booking Designs Fail

- ❌ **Global `synchronized` on the entire `ParkingLot` or `Theater`:** Blocks Gate 2 (Floor 3) while Gate 1 (Floor 1) parks a car—killing throughput!
- ❌ **No Hold / TTL on Seat Selection:** User A selects Seat `A1` in BookMyShow and takes 5 minutes to pay; meanwhile User B also buys `A1`!

---

## Core Technical Intuition — The Resource Allocation Skeleton

```text
Entry / Search ──► [ AllocationStrategy ] (Nearest / LowestFloor / ContiguousSeats)
                         │
                         ▼
               [ Fine-Grained Lock / SeatLock (TTL) ]
                         │
                         ▼
               [ Ticket / Booking + PricingStrategy ]
```

### Deep-Dive 1: Design Parking Lot System (The #1 Fresher LLD!)
- **Core Entities:** `ParkingLot` (Singleton/Facade), `ParkingFloor`, `ParkingSpot(id, SpotType, isOccupied, parkedVehicle)`, `Vehicle(plate, VehicleType)`, `Ticket(id, entryTime, spot, vehicle)`, `Gate(EntryGate, ExitGate)`.
- **Key Patterns:**
  - **Strategy:** `SpotAssignmentStrategy` (Nearest to entrance / Floor-wise) & `PricingStrategy` (Hourly / Flat / Weekend).
  - **Factory:** `SpotFactory` / `PricingStrategyFactory`.
- **Concurrency:** Synchronize **per `ParkingSpot`** (`synchronized(spot)` or `ConcurrentHashMap` + `AtomicBoolean.compareAndSet(false, true)`) so 2 entry gates never assign the same spot simultaneously!

### Deep-Dive 2: Design BookMyShow / Movie Ticket Booking
- **Core Entities:** `City`, `Theater`, `Screen`, `Movie`, `Show`, `ShowSeat(seat, price, SeatStatus: AVAILABLE | LOCKED | BOOKED)`, `Booking`, `Payment`.
- **Key Mechanism (Seat Lock Manager):**
  1. User picks seats $\rightarrow$ `SeatLockProvider.lockSeats(show, seats, userId, timeoutSec=300)` atomically marks them `LOCKED` in-memory/Redis with expiry timestamp!
  2. Payment succeeds $\rightarrow$ convert `LOCKED -> BOOKED`.
  3. Timeout or payment fails $\rightarrow$ background cleaner/lazy expiry releases lock back to `AVAILABLE`!

---

## ☕ Core Java Blueprint (Parking Spot Atomic Reservation)

```java
enum VehicleType { BIKE, CAR, TRUCK }
enum SpotType    { COMPACT, REGULAR, LARGE }

class ParkingSpot {
    private final String id;
    private final SpotType type;
    private final AtomicBoolean occupied = new AtomicBoolean(false);
    private Vehicle vehicle;

    public ParkingSpot(String id, SpotType type) { this.id = id; this.type = type; }

    public boolean tryPark(Vehicle v) {
        if (!occupied.compareAndSet(false, true)) return false; // Lock-free atomic check-and-set!
        this.vehicle = v;
        return true;
    }

    public void vacate() {
        this.vehicle = null;
        this.occupied.set(false);
    }
}
```

---

## 🎯 Question Progression

1. **Must Master:** Draw the complete Class Diagram + Interfaces for **Parking Lot** (multi-floor, multi-entry gate, extensible pricing).
2. **Must Master:** Walk through the **BookMyShow Seat Locking** flow when 2 users click Seat `E5` at the exact same millisecond.
3. **Core:** Adapt this same skeleton to **Amazon Locker** (matching package size Small/Medium/Large to locker compartments + OTP pickup code) and **Car Rental / Hotel Booking** (date-range overlap check: `start1 < end2 && start2 < end1`).

---

## 🏆 Mastery Criteria

- [ ] Code Parking Lot cleanly from scratch in 40 minutes using Strategy + atomic spot reservation.
- [ ] Explain temporary `SeatLock` with TTL for BookMyShow / Ticketmaster.

---

## ➡️ Next Step

Move to **[Pattern 02: Stateful Machines & Schedulers](./Pattern-02-Stateful-Machines-and-Schedulers.md)**!

