# Pattern 2: Deadlocks, Banker's Algorithm & Starvation

> Understand the 4 necessary conditions for Deadlock, how to break them, and how Banker's Algorithm guarantees a **Safe State**.

---

## Core Technical Intuition — The 4 Necessary Conditions (Coffman)

**ALL 4 must hold simultaneously** for a deadlock to occur. Break **any one**, and deadlock becomes impossible!

| Condition | Meaning | How to Break It (Prevention) |
|-----------|---------|------------------------------|
| **1. Mutual Exclusion** | Resource cannot be shared | Make resource shareable (read-only / spooling) — often impossible for printers/locks |
| **2. Hold & Wait** | Thread holds Resource A while waiting for Resource B | Force thread to request **all** resources upfront, or release held ones before requesting |
| **3. No Preemption** | OS cannot forcibly yank a held resource away | If a request fails, forcibly release currently held resources |
| **4. Circular Wait** | $P_1 \rightarrow P_2 \rightarrow \dots \rightarrow P_1$ cycle | **Resource Ordering!** Assign IDs to locks and always acquire in **ascending order** (Practical gold standard!) |

### Deadlock vs. Starvation
- **Deadlock:** Processes are **permanently blocked** waiting on each other (0 progress forever).
- **Starvation (Livelock/Scheduling):** Process is **ready** to run, but keeps getting skipped by higher-priority jobs (Fix: **Aging**).

---

## 🛠️ Deadlock Avoidance: Banker's Algorithm Trace

Concept: Before granting a resource request, simulate granting it and check if there exists **at least one Safe Sequence** where every process can finish using `Need = Max - Allocation <= Available`:

| Process | Allocation `(A B C)` | Max `(A B C)` | Need (`Max - Alloc`) | Available `(3 3 2)` |
|---------|----------------------|---------------|----------------------|---------------------|
| `P0` | `0 1 0` | `7 5 3` | `7 4 3` | Check `P1`: `1 2 2 <= 3 3 2` ✅ $\rightarrow$ New Avail: `3 3 2 + 2 0 0 = 5 3 2` |
| `P1` | `2 0 0` | `3 2 2` | `1 2 2` | Check `P3`: `0 1 1 <= 5 3 2` ✅ $\rightarrow$ New Avail: `7 4 3` |
| `P2` | `3 0 2` | `9 0 2` | `6 0 0` | Check `P4`: `4 3 1 <= 7 4 3` ✅ $\rightarrow$ New Avail: `7 4 5` |
| `P3` | `2 1 1` | `2 2 2` | `0 1 1` | Check `P0`: `7 4 3 <= 7 4 5` ✅, then `P2`: `6 0 0 <= 7 5 5` ✅ |
| `P4` | `0 0 2` | `4 3 3` | `4 3 1` | **Safe Sequence:** `<P1, P3, P4, P0, P2>` ✅ |

---

## 🎯 Question Progression

1. **Foundation:** Name the 4 necessary conditions for Deadlock and the easiest one to break in real backend code (**Circular Wait** via lock ordering).
2. **Core:** Contrast Deadlock **Prevention**, **Avoidance (Banker's)**, **Detection (Resource Allocation Graph)**, and **Recovery (Kill victim / Rollback)**.
3. **Core:** Contrast **Deadlock** vs **Starvation** vs **Livelock**.
4. **Interview Hidden:** Why do Linux/Windows mostly **ignore** deadlocks (Ostrich Algorithm) for user-space locks instead of running Banker's Algorithm on every `malloc`/mutex?
   - *Hint:* Banker's requires knowing `Max` resources upfront and costs $O(m \cdot n^2)$ per request—too slow for general OSes!

---

## 🏆 Mastery Criteria

- [ ] Recite the 4 Coffman conditions and how each is prevented.
- [ ] Run Banker's Algorithm safety check to find a Safe Sequence.
- [ ] Distinguish Deadlock vs Starvation cleanly.

---

## ➡️ Next Step

Move to **[Section 04: Memory Management & Virtual Memory](../04-Memory-Management-and-Virtual-Memory/README.md)**!

