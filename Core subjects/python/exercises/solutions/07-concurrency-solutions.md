# ✅ Solutions — 07 Concurrency & GIL

1. **Hybrid:** Use **`asyncio` / `ThreadPoolExecutor`** for the network fetch phase (I/O-bound), then pass payloads to a **`ProcessPoolExecutor`** (CPU-bound) if heavy parsing bottlenecks a single core!
2. ```python
   import asyncio
   async def task(i):
       await asyncio.sleep(1)
       return i
   async def main():
       res = await asyncio.gather(task(1), task(2), task(3))
       print(res)
   asyncio.run(main())
   ```

