# 01 — The GIL, Threading, Multiprocessing & Asyncio

> In standard CPython, **only ONE thread can execute Python bytecode at any instant** because of the **Global Interpreter Lock (GIL)**. Picking the wrong concurrency tool makes Python programs *slower*, not faster!

---

## 1. What Is the GIL & Why Does It Exist?

CPython uses **Reference Counting** (`ob_refcnt`) on every object. Without a global lock (or heavy fine-grained locks on every tiny `int`/`list`), two threads updating `ob_refcnt` concurrently would corrupt memory and crash!
- **Crucial Detail:** Threads **RELEASE the GIL while waiting on I/O** (network HTTP calls, DB queries, file reads, `time.sleep`)!

---

## 2. Choosing the Right Concurrency Tool (Interview Matrix!)

| Workload Type | Bottleneck | Best Tool | Why? |
|---|---|---|---|
| **I/O-Bound (10–100 blocking HTTP/DB calls)** | Waiting on network/disk | **`threading`** (`ThreadPoolExecutor`) | Threads release the GIL while waiting on I/O; overlap wait times! |
| **I/O-Bound (10,000+ concurrent connections)** | High thread stack/switch cost | **`asyncio` (`async`/`await`)** | Single-threaded **cooperative Event Loop**—tasks `await` I/O with tiny memory footprint! *(Blocking `time.sleep()` inside `async def` freezes the whole loop—use `await asyncio.sleep()`!)* |
| **CPU-Bound (Image processing, hashing, heavy math)** | CPU core execution | **`multiprocessing`** (`ProcessPoolExecutor`) | Spawns separate OS processes—**each process has its own Python interpreter and its own GIL**, utilizing all CPU cores truly in parallel! |

*(Note: Python `threading` still needs `threading.Lock` for shared `count += 1` across context switches—bytecode interleaving can still cause race conditions even with the GIL!)*

---

## 🏆 Mastery Criteria

- [ ] Explain why the GIL exists (CPython refcount safety) and when threads release it (I/O!).
- [ ] Pick accurately between `threading`, `asyncio`, and `multiprocessing` for any backend/CPU scenario.
- [ ] Explain why `time.sleep()` or `requests.get()` inside `async def` breaks `asyncio` concurrency.

---

**Next:** [Module 08 — File I/O & Modern Pythonic Idioms](../08-io-and-modern-python/README.md)

