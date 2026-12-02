# Pattern 1: File Allocation, Inodes, Disk Scheduling & RAID

> Bridge OS concepts down to physical storage: how files are indexed, how disk seeks are ordered, and how RAID arrays survive drive failures.

---

## Core Technical Intuition

### 1. File Allocation Methods & Directory Structures
- **Contiguous:** Fast sequential & random access, **but** suffers external fragmentation & hard to grow files.
- **Linked:** Zero external fragmentation, **but** random access is $O(N)$ pointer-chasing + pointer space overhead.
- **Indexed (Unix Inode):** Each file has an **Inode (Index Node)** storing metadata (**permissions, owner, size, timestamps, link count — NOT the filename!** Directory entries map `filename -> inode_number`!) + direct/indirect block pointers. Supports fast random access & file growth!
- **Directory Structures:** Single-Level (name collisions), Two-Level (per-user folder), Tree-Structured (standard hierarchical folders + paths).

### 2. Disk Scheduling Algorithms (Minimizing Head Seek Time)
| Algorithm | How It Moves | Trade-Off |
|-----------|-------------|-----------|
| **FCFS** | Services requests in arrival order | Fair, terrible seek distance |
| **SSTF** (Shortest Seek Time First) | Picks closest track next | Low avg seek, **can starve** far outer tracks |
| **SCAN (Elevator)** | Sweeps all the way to one end (`0` or `max`), reverses | No starvation! |
| **C-SCAN (Circular SCAN)** | Sweeps to end, jumps back to `0` without servicing on return | Uniform wait times across all tracks |
| **LOOK / C-LOOK** | Like SCAN/C-SCAN, **but** reverses at the *last request* instead of hitting disk boundary `0`/`max` | Avoids wasted edge travel |

### 3. RAID Levels (Redundant Array of Independent Disks)
| RAID | Mechanism | Min Disks | Speed vs Fault Tolerance |
|------|-----------|:---------:|--------------------------|
| **RAID 0** | Striping only | 2 | Max read/write speed, **ZERO redundancy** (1 disk dies = total loss!) |
| **RAID 1** | Mirroring (exact copy) | 2 | Safe (survives 1 disk failure), 50% storage efficiency |
| **RAID 5** | Striping + **Distributed Parity** | 3 | Survives **1 disk failure**; good reads, slower writes (parity calc) |
| **RAID 6** | Striping + **Dual Parity** | 4 | Survives **2 simultaneous disk failures** |
| **RAID 10 (1+0)** | Mirror pairs, then Stripe across mirrors | 4 | Best speed + high safety (standard for production DBs!), 50% capacity |

---

## 🎯 Question Progression

1. **Foundation:** Does a Unix **Inode** store the file's name? *(No! Directory entry maps `name -> inode_id`, which is why **Hard Links** share the same inode!).*
2. **Core:** Contrast **RAID 0, 1, 5, 6, and 10**—which would you pick for a production database and why?
3. **Core:** Compare **SCAN** vs **C-SCAN** vs **LOOK** disk scheduling.

---

## 🏆 Mastery Criteria

- [ ] Explain what an Inode stores (and why filenames live in directories).
- [ ] Compare RAID 0, 1, 5, 6, 10 trade-offs confidently.
- [ ] Trace Disk Scheduling seek counts cleanly.

---

## ➡️ Next Step

Move to **[Interview Execution](../interview-execution/README.md)** to drill the Top 15 OS Interview Questions!

