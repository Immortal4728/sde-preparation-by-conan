# Pattern 2: IPC, System Calls & Threading Models

> Understand how OS processes communicate (**IPC**), how Unix spawns processes (**`fork()` / `exec()` / `wait()`**), and how **Zombie vs Orphan** processes happen.

---

## Core Technical Intuition

### 1. Inter-Process Communication (IPC)
| Mechanism | How It Works | Speed & Trade-off |
|-----------|-------------|-------------------|
| **Shared Memory** | Two processes map the same physical RAM page | **Fastest** (zero kernel copy per read/write), needs manual Mutex/Semaphore sync |
| **Message Passing / Pipes / Sockets** | Kernel copies messages (`send`/`recv`, `pipe`, TCP/Unix sockets) | **Safer** (no race conditions, works across network), slightly slower (kernel copy) |

### 2. Essential POSIX System Calls
- **`fork()`:** Duplicates the calling process. Returns **`0`** to the Child, **`child_pid > 0`** to the Parent! *(Uses Copy-on-Write so RAM isn't copied until modified).*
- **`exec()`:** Replaces the current process's memory image with a brand-new program (PID stays the same).
- **`wait()`:** Parent pauses until a child finishes and **reaps its exit status** from the process table.
- **`open()` / `read()` / `write()`:** File I/O system calls switching User $\rightarrow$ Kernel mode.

### 3. Zombie vs. Orphan Process (Classic Interview Trap!)
- **Zombie Process:** Child has **terminated**, but Parent hasn't called `wait()` yet—so Child's PCB entry stays stuck in the process table! *(Fix: Parent calls `wait()`, or kill Parent so `init` adopts & reaps it).*
- **Orphan Process:** Parent **died** while Child is still running. The OS immediately re-parents the Orphan to `init` / `systemd` (PID 1), which cleans it up safely.

### 4. User-Level Threads vs. Kernel-Level Threads & Models
- **User-Level Threads:** Managed by a user library; Kernel knows nothing. Fast switching, **but** if 1 thread blocks on I/O, the **entire process blocks**!
- **Kernel-Level Threads:** Managed by OS Kernel. Can run on multiple CPU cores truly in parallel; slower kernel-mode switching.
- **Mapping Models:**
  - **Many-to-One:** Many user threads $\rightarrow$ 1 kernel thread (no multi-core parallelism).
  - **One-to-One:** 1 user thread $\rightarrow$ 1 kernel thread (used by Java `Thread` / Linux NPTL / Windows).
  - **Many-to-Many:** Multiplexes $M$ user threads onto $N$ kernel threads (e.g., Go goroutines / Java Virtual Threads).

---

## 🎯 Question Progression

1. **Foundation:** If a program calls `fork(); fork();`, how many total processes exist? *(Answer: $2^2 = 4$ processes!)*
2. **Core:** Contrast **Shared Memory** vs **Message Passing** IPC—when would you pick each?
3. **Core:** What is the difference between a **Zombie** and an **Orphan** process, and which one wastes process table slots?
4. **Core:** Why did Java 21 introduce **Virtual Threads** (Many-to-Many) over traditional OS threads (One-to-One)?
   - *Hint:* OS threads cost ~1MB stack + kernel scheduling; Virtual Threads let 1M concurrent tasks multiplex onto a few OS threads!

---

## 🏆 Mastery Criteria

- [ ] Trace `fork()` return values and predict process counts for multiple `fork()` calls.
- [ ] Explain Zombie vs Orphan and Many-to-One vs One-to-One vs Many-to-Many cleanly.

---

## ➡️ Next Step

Move to **[Section 02: CPU Scheduling](../02-CPU-Scheduling/README.md)**!

