# 🎯 Exercises 08 — Java I/O Fundamentals

> Solve before checking [I/O Solutions](./solutions/08-io-solutions.md).

---

## Challenge 1 — Streaming Log Analyzer (Memory-Safe)
Write a method `Map<String, Integer> countLogLevels(Path logFile)` that reads a potentially huge log file line-by-line (each line starts with `INFO`, `WARN`, or `ERROR`), counts occurrences without loading the whole file into memory, and closes the file cleanly even if an `IOException` occurs.

## Challenge 2 — File Copy Using Buffered Byte Streams
Write `void copyBinary(Path src, Path dest)` using `InputStream` / `OutputStream` with a fixed `byte[8192]` buffer and `try-with-resources`. Why shouldn't you use `BufferedReader` / `PrintWriter` for copying a `.png` image?

