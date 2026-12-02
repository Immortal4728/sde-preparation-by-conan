# ⏱️ CPU Scheduling — Patterns & Fundamentals

> Understand how the OS decides which Ready process gets the CPU next—and how to calculate Turnaround Time & Waiting Time in interview numericals.

---

## 📖 Essential Formulas (Must Memorize!)

- **Completion Time (CT):** Timestamp when process finishes execution.
- **Turnaround Time (TAT):** $\text{CT} - \text{Arrival Time}$ (Total time spent in system).
- **Waiting Time (WT):** $\text{TAT} - \text{Burst Time}$ (Time spent sitting in Ready Queue).
- **Response Time (RT):** $\text{First CPU Start Time} - \text{Arrival Time}$ (Crucial for interactive apps!).
- **Throughput:** Number of processes completed per unit time.

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: Non-Preemptive & Preemptive Scheduling](./Pattern-01-Non-Preemptive-and-Preemptive-Scheduling.md) | FCFS, SJF/SRTF, Round Robin, Priority + Aging, MLQ/MLFQ | *"Which algorithm optimizes waiting time vs response time, and where do Convoy Effect & Starvation happen?"* |

