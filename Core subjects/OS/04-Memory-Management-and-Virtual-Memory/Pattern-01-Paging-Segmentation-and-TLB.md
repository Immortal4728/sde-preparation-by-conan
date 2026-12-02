# Pattern 1: Paging, Segmentation & TLB

> Eliminate External Fragmentation by slicing memory into fixed-size **Pages** and **Frames**, and accelerate translation with the **TLB**.

---

## Core Technical Intuition

### 1. Contiguous Allocation vs. Paging vs. Segmentation
- **Contiguous Allocation:** Causes **External Fragmentation** (total free RAM is 10MB, but split into ten 1MB holes so a 4MB process can't fit!). Allocation strategies: First Fit, Best Fit, Worst Fit.
- **Paging:** Divides Logical memory into fixed-size **Pages** (e.g., 4KB) and Physical RAM into equal **Frames** (4KB).
  - ✅ **Zero External Fragmentation!**
  - ⚠️ Small **Internal Fragmentation** (unused space inside the *last* page of a process).
- **Segmentation:** Divides memory into logical variable-size chunks (`Code`, `Stack`, `Heap`). Easy protection/sharing, **but** brings back External Fragmentation!
- **Memory-Mapped I/O (`mmap`):** Maps a file directly into the process's virtual address space so reading the file looks like reading RAM (skips extra user-space buffer copies!).

### 2. Address Translation & The TLB (Translation Lookaside Buffer)
```text
CPU emits Logical Address: [ Page Number (p) | Offset (d) ]
                                  │
                    ┌─────────────┴─────────────┐
                    ▼ (Fast Check!)             ▼ (If TLB Miss)
            [ TLB Hardware Cache ]      [ Page Table in RAM ] (Extra RAM hop!)
                    │                           │
                    └─────────────┬─────────────┘
                                  ▼
            Physical Address: [ Frame Number (f) | Offset (d) ] ──► RAM!
```
- **Why TLB?** Without TLB, **every** memory access would require **2 RAM accesses** (1 for Page Table, 1 for actual data—cutting speed in half!). TLB is a tiny ultra-fast associative cache (~98%+ hit rate) inside the MMU.

---

## 🔍 Quick Effective Access Time (EAT) Numerical
If TLB lookup = $10\text{ ns}$, RAM access = $100\text{ ns}$, and TLB Hit Ratio = $90\%$:
- Hit ($0.90$): $10 + 100 = 110\text{ ns}$
- Miss ($0.10$): $10 + 100\text{ (Page Table)} + 100\text{ (Data)} = 210\text{ ns}$
- $\text{EAT} = 0.9(110) + 0.1(210) = 99 + 21 = 120\text{ ns}$

---

## 🎯 Question Progression

1. **Foundation:** Contrast **Logical vs. Physical Address Space** (MMU translates at runtime).
2. **Foundation:** Contrast **Internal vs. External Fragmentation** (Paging vs Segmentation).
3. **Core:** What is a **TLB**, and what happens step-by-step on a **TLB Miss**?
4. **Core:** Why is a Page Size always a power of 2 (e.g. $4\text{ KB} = 2^{12}$)? *(Splitting address into `(p, d)` becomes a free bit-slice without division!).*

---

## 🏆 Mastery Criteria

- [ ] Explain Paging vs Segmentation and Internal vs External Fragmentation clearly.
- [ ] Trace Logical $\rightarrow$ TLB/Page Table $\rightarrow$ Physical translation and compute EAT.

---

## ➡️ Next Step

Move to **[Pattern 02: Virtual Memory, Page Replacement & Thrashing](./Pattern-02-Virtual-Memory-Page-Replacement-and-Thrashing.md)**!

