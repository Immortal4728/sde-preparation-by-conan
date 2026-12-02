# Pattern 2: Virtual Memory, Page Replacement & Thrashing

> Run programs larger than physical RAM using **Demand Paging**—while avoiding **Belady's Anomaly** and catastrophic **Thrashing**.

---

## Core Technical Intuition

### 1. Demand Paging & Page Fault Lifecycle
Pages stay on disk until actually accessed! When CPU accesses a page whose **Valid/Invalid bit = Invalid (`0`)**:
1. Hardware traps to OS (**Page Fault**).
2. OS checks if address is legal (if illegal $\rightarrow$ **Segfault!**).
3. OS finds a free RAM Frame (or **evicts** a victim page using a Page Replacement Algorithm—writing it back to disk if its **Dirty Bit = 1**!).
4. OS loads page from disk into RAM Frame, sets Valid bit = `1`, restarts the failed instruction!

### 2. Page Replacement Algorithms
| Algorithm | Evicts Which Page? | Key Property |
|-----------|--------------------|--------------|
| **FIFO** | Oldest loaded page | Simple queue, **but** suffers from **Belady's Anomaly** (more RAM frames $\rightarrow$ *MORE* page faults!). |
| **Optimal** | Page not used for the longest time in the **future** | Theoretical best (minimum faults); impossible to build in real OS (benchmark only). |
| **LRU (Least Recently Used)** | Page unused for the longest time in the **past** | Great real-world approximation (Zero Belady's Anomaly—stack algorithm); implemented via `HashMap + Doubly Linked List` in interviews! |
| **Clock (Second Chance)** | Circular FIFO checking a **Reference Bit (`0/1`)** | Cheap hardware approximation of LRU used in real OS kernels. |

### 3. Thrashing & Working Set Model
- **Thrashing:** System spends **more time swapping pages to/from disk** than executing CPU instructions (CPU utilization drops to near 0%!).
- **Cause:** Degree of multiprogramming is too high—active processes don't have enough frames to hold their **Working Set** (actively used pages).
- **Fix:** **Working Set Model** (track active pages in last $\Delta$ references; if total demand > RAM, suspend some processes) or **Page Fault Frequency (PFF)** control.

---

## 🔍 Numerical Trace: Page Faults for `7, 0, 1, 2, 0, 3, 0, 4` (3 Frames)

- **FIFO:** `7(M), 0(M), 1(M), 2(M, evict 7), 0(Hit), 3(M, evict 0), 0(M, evict 1), 4(M, evict 2)` $\rightarrow$ **7 Page Faults**
- **LRU:** `7(M), 0(M), 1(M), 2(M, evict 7), 0(Hit), 3(M, evict 1), 0(Hit), 4(M, evict 2)` $\rightarrow$ **6 Page Faults**
- **Optimal:** `7(M), 0(M), 1(M), 2(M, evict 7), 0(Hit), 3(M, evict 1), 0(Hit), 4(M, evict 3)` $\rightarrow$ **6 Page Faults**

*(Classic Belady's Anomaly sequence to test FIFO on: `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5` — 3 frames gives **9 faults**, 4 frames gives **10 faults**!)*

---

## 🎯 Question Progression

1. **Foundation:** Trace every step the OS performs when a **Page Fault** occurs.
2. **Core:** Compare **FIFO**, **LRU**, and **Optimal** on reference string `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5` with 3 and 4 frames.
3. **Core:** What is **Belady's Anomaly**, and why does **LRU** never suffer from it?
4. **Core:** What is **Thrashing**, and why does increasing multiprogramming suddenly crash CPU utilization?

---

## 🏆 Mastery Criteria

- [ ] Trace Page Fault handling and explain why Disk swap is orders of magnitude slower than RAM.
- [ ] Calculate Page Faults cleanly for FIFO, LRU, and Optimal.
- [ ] Explain Belady's Anomaly and Thrashing + Working Set solution.

---

## ➡️ Next Step

Move to **[Section 05: File Systems & Storage](../05-File-Systems-and-Storage/README.md)**!

