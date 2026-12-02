# Pattern 1: Non-Preemptive & Preemptive CPU Scheduling

> Balance **throughput**, **waiting time**, **fairness**, and **response time** across the 6 classic CPU scheduling algorithms.

---

## Core Technical Intuition — Algorithm Comparison

| Algorithm | Preemptive? | Core Idea | Major Problem / Trade-off |
|-----------|:-----------:|-----------|---------------------------|
| **FCFS** | No | Run in arrival order (FIFO queue) | **Convoy Effect:** One huge CPU-bound job stalls 100 tiny jobs behind it! |
| **SJF** | No | Shortest Burst Time first | Optimal average Waiting Time, **but** long jobs suffer **Starvation** (plus burst time isn't known in advance!). |
| **SRTF** | **Yes** | Shortest Remaining Time First | Preemptive SJF; even lower avg WT, higher context switch overhead + starvation. |
| **Priority** | Both | Highest priority runs first | Low-priority processes **starve** $\rightarrow$ **Fix: Aging** (gradually boost priority over time). |
| **Round Robin (RR)** | **Yes** | Fixed **Time Quantum ($q$)** circular queue | Best **Response Time** & zero starvation! Too small $q$ = context switch overhead; too large $q$ = degrades into **FCFS**! |
| **MLQ / MLFQ** | **Yes** | Multiple priority queues; **MLFQ** moves jobs between queues based on CPU behavior | Used in real OSes (Linux/Windows): rewards I/O-bound interactive jobs, prevents starvation via aging. |

---

## 🔍 Step-by-Step Numerical Trace (Round Robin, Quantum = 3)

Processes: `P1(Arrival=0, Burst=5)`, `P2(Arrival=1, Burst=3)`, `P3(Arrival=2, Burst=1)`

**Gantt Chart:**
```text
|  P1 (rem 2)  |  P2 (done)  |  P3 (done)  |  P1 (done)  |
0              3             6             7             9
```
- **Queue trace:**
  - `t=0`: `P1` runs `[0..3]`. Meanwhile `P2` (t=1) & `P3` (t=2) arrive $\rightarrow$ Ready Queue: `[P2, P3, P1]`.
  - `t=3`: `P2` runs `[3..6]` (finishes, `CT=6`).
  - `t=6`: `P3` runs `[6..7]` (finishes, `CT=7`).
  - `t=7`: `P1` runs `[7..9]` (finishes, `CT=9`).
- **Results:**
  - `P1`: $\text{TAT} = 9 - 0 = 9$, $\text{WT} = 9 - 5 = 4$
  - `P2`: $\text{TAT} = 6 - 1 = 5$, $\text{WT} = 5 - 3 = 2$
  - `P3`: $\text{TAT} = 7 - 2 = 5$, $\text{WT} = 5 - 1 = 4$
  - **Avg WT** $= (4 + 2 + 4)/3 = 3.33$

---

## 🎯 Question Progression

1. **Foundation:** Explain the **Convoy Effect** in FCFS with an example.
2. **Foundation:** What happens in Round Robin if Time Quantum $q \rightarrow \infty$ vs $q \rightarrow 0$?
3. **Core:** Solve the Gantt Chart, Avg TAT, and Avg WT for `P1(0, 6), P2(1, 4), P3(2, 2)` using **SRTF** and **Round Robin ($q=2$)**.
4. **Core:** How does **Aging** solve starvation in Priority Scheduling?
5. **Interview Hidden:** Why do interactive desktop OSes use **MLFQ** instead of pure SJF?
   - *Hint:* OS doesn't know future burst times, and interactive apps need immediate Response Time without starving background tasks.

---

## 🏆 Mastery Criteria

- [ ] Draw Gantt charts and compute CT, TAT, WT for FCFS, SJF, SRTF, and Round Robin cleanly.
- [ ] Explain Preemptive vs Non-Preemptive, Convoy Effect, Aging, and MLFQ.

---

## ➡️ Next Step

Move to **[Section 03: Synchronization & Deadlocks](../03-Synchronization-and-Deadlocks/README.md)**!

