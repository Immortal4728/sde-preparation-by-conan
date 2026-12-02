# 🎯 OS Interview Quick Reference Card

- **Memory Split:** Process owns private Code/Data/Heap; Threads share those and own private Stack + Registers + PC.
- **Zombie vs Orphan:** Zombie = dead child, parent didn't call `wait()`. Orphan = living child, parent died (adopted by PID 1).
- **Scheduling:** FCFS $\rightarrow$ Convoy Effect. SJF $\rightarrow$ Optimal WT, starves long jobs. RR $\rightarrow$ Fair, best Response Time. Priority $\rightarrow$ Fix starvation via **Aging**.
- **Sync:** Mutex has **ownership** (locker unlocks). Semaphore is **signaling** (counting permits). Producer-Consumer: `wait(empty)` *before* `wait(mutex)`.
- **Deadlock:** Mutual Exclusion, Hold & Wait, No Preemption, Circular Wait. Break Circular Wait via **lock ordering**.
- **Memory:** Paging eliminates External Fragmentation; Segmentation reintroduces it. TLB caches Page $\rightarrow$ Frame mappings. LRU never suffers Belady's Anomaly; FIFO does.

