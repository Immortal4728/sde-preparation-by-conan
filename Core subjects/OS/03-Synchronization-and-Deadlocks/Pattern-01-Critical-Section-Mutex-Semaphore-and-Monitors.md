# Pattern 1: Critical Section, Mutex, Semaphore & Monitors

> Protect shared resources accurately using locks, semaphores, and condition variables—while avoiding Priority Inversion.

---

## Core Technical Intuition

### 1. The 3 Requirements of Any Critical Section Solution
1. **Mutual Exclusion:** Only 1 thread inside the Critical Section at a time.
2. **Progress:** If no thread is inside, a waiting thread shouldn't be blocked forever by outside threads.
3. **Bounded Waiting:** A waiting thread must eventually get its turn (no infinite starvation).

### 2. Mutex vs. Semaphore vs. Monitor (Classic Interview Question!)

| Feature | **Mutex** | **Semaphore (Binary / Counting)** | **Monitor** |
|---------|-----------|-----------------------------------|-------------|
| **Concept** | **Locking mechanism** (Ownership!) | **Signaling mechanism** (`wait()/P` and `signal()/V`) | High-level OOP construct (Lock + Condition Variables, e.g., Java `synchronized`) |
| **Ownership** | **Only the thread that locked it can unlock it!** | Any thread can call `signal()` to wake another | Managed automatically by compiler/runtime |
| **Value Range** | Locked / Unlocked (1 resource) | `0` or `1` (Binary) / `0..N` (Counting for resource pools) | Mutual exclusion + `wait()/notify()` queues |

### 3. The 3 Classical Synchronization Problems
1. **Producer-Consumer (Bounded Buffer):** Needs **1 Mutex** (protect buffer) + **2 Counting Semaphores** (`empty = N`, `full = 0`) so Producer sleeps when full and Consumer sleeps when empty.
2. **Readers-Writers:** Multiple Readers can read simultaneously; Writers need **exclusive** access. *(Trap: Naive reader-preference starves Writers!).*
3. **Dining Philosophers:** 5 philosophers, 5 forks; if everyone grabs left fork first $\rightarrow$ **Deadlock**! *(Fix: Pick lower-numbered fork first, or limit to 4 at table).*

### 4. Priority Inversion & Priority Inheritance
- **Bug:** Low-priority Thread $L$ holds Mutex $M$. High-priority Thread $H$ needs $M$ and waits. Medium-priority Thread $M_{med}$ keeps preempting $L$, so $H$ is stuck waiting behind $M_{med}$!
- **Fix (Priority Inheritance):** Temporarily boost $L$'s priority to $H$'s level until $L$ releases the mutex.

---

## 🎯 Question Progression

1. **Foundation:** Why is a Binary Semaphore **NOT** identical to a Mutex? *(Ownership + Priority Inheritance).*
2. **Core:** Write pseudocode solving **Producer-Consumer** using `mutex`, `empty`, and `full` semaphores. *(Trap: Locking `mutex` BEFORE `wait(empty)` causes Deadlock!).*
3. **Core:** How do you solve **Dining Philosophers** without deadlock?
4. **Interview Hidden:** A spacecraft OS rebooted repeatedly because a low-priority weather task held a bus lock needed by a high-priority control task, while a medium-priority comms task kept running. Name the bug and fix! *(Priority Inversion $\rightarrow$ Priority Inheritance).*

---

## 🏆 Mastery Criteria

- [ ] Contrast Mutex, Binary/Counting Semaphore, and Monitor clearly.
- [ ] Explain Producer-Consumer semaphore ordering (`wait(empty)` *before* `wait(mutex)`!).
- [ ] Explain Priority Inversion and Priority Inheritance.

---

## ➡️ Next Step

Move to **[Pattern 02: Deadlocks, Banker's Algorithm & Starvation](./Pattern-02-Deadlocks-Bankers-Algorithm-and-Starvation.md)**!

