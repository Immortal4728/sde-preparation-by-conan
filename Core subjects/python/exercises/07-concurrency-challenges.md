# 🎯 Exercises 07 — Concurrency & GIL

1. An API endpoint scrapes 200 URLs and then parses heavy XML/CPU regex on each response. Should you use `threading`, `asyncio`, `multiprocessing`, or a hybrid? Explain why.
2. Write a tiny `asyncio` script running 3 coroutines concurrently with `asyncio.gather()` that finishes in ~1 second total despite each awaiting 1 second.

