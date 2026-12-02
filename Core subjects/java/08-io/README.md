# 📁 Module 08: Java I/O Fundamentals (Concise & Practical)

> Keep I/O practical: understand **Byte vs. Character streams**, **Buffered I/O**, modern **`Path`/`Files` (NIO.2)**, and leak-proof **`try-with-resources`**.

---

## 🗺️ Module Structure

| Document | Core Focus | Key Question Answered |
|---|---|---|
| [01 — Files, Paths, Streams & NIO Basics](./01-files-paths-streams-and-nio.md) | `Path`/`Files`, Byte vs Character streams, `BufferedReader`/`BufferedWriter`, NIO basics | *"Why wrap `FileReader` in `BufferedReader`, and when should you stream lines instead of `Files.readAllLines()`?"* |

---

## 🧪 Hands-On Practice

- **Blank-Editor Challenges:** [Exercises 08 — Java I/O](../exercises/08-io-challenges.md)

---

## 🏆 Module Mastery Checklist

- [ ] Contrast Byte Streams (`InputStream`/`OutputStream`) vs Character Streams (`Reader`/`Writer`).
- [ ] Explain why `BufferedReader` beats unbuffered `FileReader` (fewer OS system calls).
- [ ] Use modern `java.nio.file.Path` & `Files` safely with `try-with-resources` (including streaming large files with `Files.lines()`).

