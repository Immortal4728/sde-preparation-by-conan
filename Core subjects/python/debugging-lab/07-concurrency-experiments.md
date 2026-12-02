# 🧪 Debugging Lab 07 — GIL & Concurrency

1. **CPU-Bound GIL Contention:** Run a heavy sum loop (`sum(range(50_000_000))`) across 4 threads (`ThreadPoolExecutor`) vs 4 processes (`ProcessPoolExecutor` inside `if __name__ == "__main__":`)—measure time and watch `ProcessPoolExecutor` crush threads on CPU work!
2. **I/O-Bound Speedup:** Simulate 10 tasks of `time.sleep(0.5)` sequentially (~5s) vs `ThreadPoolExecutor(max_workers=10)` (~0.5s).

