# 01 — Files, Paths, Buffered I/O & NIO Basics

> Every unbuffered `read()` call crosses into the OS kernel to read 1 byte/char. **Buffered I/O** reads large chunks into RAM once, making file I/O orders of magnitude faster.

---

## 1. Byte Streams vs. Character Streams

| Stream Family | Base Classes | Unit | Use For |
|---|---|---|---|
| **Byte Streams** | `InputStream`, `OutputStream` (`FileInputStream`) | Raw 8-bit bytes | Images, PDFs, ZIPs, raw binary sockets |
| **Character Streams** | `Reader`, `Writer` (`FileReader`, `BufferedReader`) | UTF-16 chars (handles encoding like UTF-8!) | Text, CSVs, JSON, log files |

*(Never read text files with raw `FileInputStream` bytes without encoding—multi-byte UTF-8 characters like emojis or accented letters will corrupt!)*

---

## 2. Buffered I/O & `try-with-resources`

Wrapping a `Reader`/`Writer` with `BufferedReader` / `BufferedWriter` adds an internal buffer (typically 8KB) to batch OS disk calls:

```java
Path path = Path.of("logs.txt"); // Modern NIO.2 Path (preferred over legacy java.io.File)

// Writing safely
try (BufferedWriter writer = Files.newBufferedWriter(path, StandardCharsets.UTF_8)) {
    writer.write("line 1");
    writer.newLine();
}

// Reading line-by-line (O(1) memory even for a 10GB file!)
try (BufferedReader reader = Files.newBufferedReader(path, StandardCharsets.UTF_8)) {
    String line;
    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
}
```

---

## 3. Practical NIO (`java.nio.file.Files` & Core Concepts)

- **Small files (convenience):** `String content = Files.readString(path);` or `List<String> lines = Files.readAllLines(path);` (Java 11+).
- **Large files (stream lazily — MUST close the `Stream`!):**
  ```java
  try (Stream<String> lines = Files.lines(path)) {
      long errors = lines.filter(l -> l.contains("ERROR")).count();
  }
  ```
- **Core NIO Concepts (`Channel` & `Buffer`):**
  - Classic `java.io` uses **blocking, stream-oriented** reads (1 thread waits on 1 stream).
  - `java.nio` introduces **Buffers** (`ByteBuffer`), **Channels** (bidirectional read/write), and **Selectors** (1 thread multiplexing thousands of non-blocking network channels—used internally by high-throughput servers like Netty and Tomcat).

---

## 4. Common Mistakes

1. Calling `Files.readAllLines(hugeFile)` on a 4GB log file $\rightarrow$ **`OutOfMemoryError`**! Always stream via `BufferedReader` or `Files.lines()`.
2. Forgetting to wrap `Files.lines(path)` in `try-with-resources` $\rightarrow$ leaks an open file descriptor!

---

## 🏆 Mastery Criteria

- [ ] Explain Byte vs Character streams and why encoding (`UTF-8`) matters.
- [ ] Explain why `Files.lines(path)` must be closed in `try-with-resources` and when `Files.readAllLines()` causes OOM.

---

**Next:** [Module 09 — Modern Java Features](../09-modern-java/README.md)

