# Pattern 1: Process vs. Thread, PCB & States

> Know exactly what lives inside a Process vs a Thread in RAM—so you can explain why thread context switches are fast, yet threads cause race conditions.

---

## 🔍 Beginner Audit: Why Do Modern Servers Use Threads Instead of Spawning 10,000 Processes?

- ❌ **10,000 Processes:** Each process needs a brand-new isolated virtual address space, page table, and PCB. Context switching flushes the **TLB (CPU memory cache)**—massive overhead!
- ✅ **Threads inside 1 Process:** Threads share the **same Heap, Global Data, Code, and Open Files**, while keeping only their own tiny **Stack + Registers + Program Counter**. Switching threads keeps the same memory map (no TLB flush)!

---

## Core Technical Intuition — Memory Layout & State Machine

```text
         PROCESS A (Isolated Memory)
┌───────────────────────────────────────────┐
│  SHARED BY ALL THREADS IN PROCESS A:      │
│  [ Code ]   [ Global Data ]   [ Heap ]    │
├─────────────────────┬─────────────────────┤
│ THREAD 1 (Private)  │ THREAD 2 (Private)  │
│  - Stack            │  - Stack            │
│  - Registers / PC   │  - Registers / PC   │
└─────────────────────┴─────────────────────┘
```

### The 5 Process States (Plus Suspend States)
```text
[ New ] ──(admitted)──► [ Ready ] ◄──(time quantum expired)── [ Running ]
                            ▲                                    │   │
                            │ (I/O complete)          (I/O wait) │   │ (exit)
                            └─────── [ Waiting / Blocked ] ◄─────┘   ▼
                                                               [ Terminated ]
```

---

## 🔍 Step-by-Step Trace: What Happens During a Context Switch?

| Step | CPU / Kernel Action | Cost Driver |
|------|---------------------|-------------|
| **1** | Hardware timer interrupt fires (or process blocks on I/O) | Mode switch: User Mode $\rightarrow$ Kernel Mode |
| **2** | Kernel saves Process A's `PC`, CPU registers, and state into **PCB A** | Register spill to RAM |
| **3** | Scheduler picks Process B; Kernel loads **PCB B** registers | Register restore |
| **4** | **Process switch only:** Switches Page Table (`CR3` register) $\rightarrow$ **TLB / Cache Cold Misses!** | Most expensive part! |

---

## 🛑 Important Pattern Boundaries

| Question | Answer |
|----------|--------|
| **If Thread 1 crashes with a Segfault / uncaught memory corruption, does Thread 2 survive?** | **No!** Threads share one address space—a fatal memory crash kills the entire **process**. (A separate process would survive!). |
| **Do two processes share a Stack or Heap?** | **Neither!** Processes are completely isolated unless explicitly using IPC (Shared Memory). |

---

## 🎯 Question Progression

1. **Foundation:** List everything stored in a **PCB (Process Control Block)**.
2. **Foundation:** Compare **Process vs. Thread** across Memory, Creation Cost, Communication, and Fault Isolation.
3. **Core:** Trace all 5 process states when a process calls `read()` on a slow disk file, then finishes.
4. **Core:** Why does switching between two processes from *different* apps cost much more than switching between two threads of the *same* app?
5. **Interview Hidden:** Your browser (Chrome) runs each tab as a separate **Process**, while your Java backend handles requests using **Threads** in a pool. Why did each choose differently?
   - *Hint:* Chrome wants crash/security **isolation** between untrusted websites; Java backend wants fast shared-memory **throughput**.

---

## 🏆 Mastery Criteria

- [ ] Draw the Process vs Thread memory split (shared Code/Data/Heap vs private Stack/Registers).
- [ ] Trace the 5-state lifecycle and explain why Context Switching has overhead (especially TLB invalidation).

---

## ➡️ Next Step

Move to **[Pattern 02: IPC, System Calls & Threading Models](./Pattern-02-IPC-System-Calls-and-Threading-Models.md)**!

