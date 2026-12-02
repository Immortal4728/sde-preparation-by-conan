# 🎯 Exercises 06 & 07 — Generators, Decorators & Concurrency

> Solve before checking [06 Solutions](./solutions/06-generators-decorators-solutions.md) and [07 Solutions](./solutions/07-concurrency-solutions.md).

## 06 Challenges (`06-generators-decorators-challenges.md`)
1. Write a generator `chunked(iterable, size)` that yields fixed-size lists of up to `size` items lazily without loading the entire input into RAM.
2. Write a parameterized `@retry(max_attempts=3)` decorator that catches `Exception` and retries up to `max_attempts` times before re-raising.

