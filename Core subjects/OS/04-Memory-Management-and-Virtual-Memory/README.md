# 🧠 Memory Management & Virtual Memory — Patterns & Fundamentals

> Understand how an app thinks it owns 100GB of contiguous RAM—when physically it's scattered across tiny 4KB frames and disk swap pages.

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: Paging, Segmentation & TLB](./Pattern-01-Paging-Segmentation-and-TLB.md) | Logical vs Physical address, Internal vs External fragmentation, Page Table, TLB | *"How does the MMU translate a virtual address to RAM, and why do we need a TLB?"* |
| [Pattern 02: Virtual Memory, Page Replacement & Thrashing](./Pattern-02-Virtual-Memory-Page-Replacement-and-Thrashing.md) | Demand Paging, Page Faults, FIFO/LRU/Optimal/Clock, Belady's Anomaly, Thrashing | *"What happens on a Page Fault, and how does the OS decide which page to evict?"* |

