# 🎯 Exercises 08 — File I/O & Modern Python

> Solve before checking [08 Solutions](./solutions/08-io-modern-solutions.md).

1. Read a huge NDJSON (newline-delimited JSON) log file using `pathlib.Path` and a generator expression so memory stays $O(1)$, yielding only objects where `"status" == 500`.
2. Combine two lists `names` and `scores` into a dict cleanly while raising `ValueError` if their lengths differ (`zip(..., strict=True)`).

