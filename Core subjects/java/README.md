# ☕ Java (SDE-1 Preparation)

You don't learn Java for SDE-1 interviews by memorizing keywords or copying video tutorials.
You learn Java by **building the mental model of execution and memory, writing code from a blank editor, breaking things on purpose, tracing every reference, and explaining *why* it behaved that way.**

**A curated, depth-first Java preparation guide for SDE-1 technical interviews, DSA execution in Java, and backend foundations.**

---

## 🎯 Who This Repository Is For

- **SDE-1 candidates & students** preparing for product-based and engineering-focused interviews.
- Anyone who learns through **first principles, experimentation, debugging, and blank-editor practice** rather than passive reading.

---

## 🧠 Learning Philosophy & Method

Never treat a file here as a passive textbook. For every concept, run this loop:

```text
Mental Model → Blank Editor Code → Compile & Run → Observe Output → Break & Debug → Manual Trace → Explain Why → Exercises
```

1. **Read the Mental Model** (understand the problem it solves and how stack/heap/threads behave).
2. **Close the file** and write a minimal experiment from scratch (`javac` + `java`).
3. **Break it intentionally** (pass `null`, mutate a shared object, race two threads, skip `hashCode()`).
4. **Trace execution manually** before running.
5. **Complete the Mastery Checklist** without notes before moving forward.

---

## 🗺️ The 9-Module Roadmap

| Module | Topic | Priority | Status |
|---|---|---|---|
| 01 | [Java Fundamentals](./01-fundamentals/README.md) | Foundation | ✅ Ready |
| 02 | [Object-Oriented Programming](./02-oop/README.md) | **High** | ✅ Ready |
| 03 | [JVM & Memory Fundamentals](./03-jvm-and-memory/README.md) | **High** | ✅ Ready |
| 04 | [Important Java Language Concepts](./04-java-language/README.md) | Core | ✅ Ready |
| 05 | [Exception Handling](./05-exception-handling/README.md) | Core | ✅ Ready |
| 06 | [Java Collections Framework](./06-collections/README.md) | **Critical** | ✅ Ready |
| 07 | [Multithreading & Concurrency](./07-concurrency/README.md) | **High** | ✅ Ready |
| 08 | [Java I/O Fundamentals](./08-io/README.md) | Concise | ✅ Ready |
| 09 | [Modern Java Features](./09-modern-java/README.md) | Core | ✅ Ready |

Supporting directories:
- `exercises/` — Blank-editor coding tasks, output prediction, and tracing drills (with separate `solutions/`).
- `debugging-lab/` — Hands-on experiments designed to expose real bugs (`ConcurrentModificationException`, hash collisions, race conditions, NPEs).
- [optional-topics/](./optional-topics/README.md) — Concise reference notes (Shallow/Deep Copy, Serialization, Bitwise essentials).

See [ROADMAP.md](./ROADMAP.md) for the complete topic breakdown and explicit exclusions.

---

## 📊 Tracking Your Progress

Use [PROGRESS.md](./PROGRESS.md) to track completed modules, experiments run, and blank-editor revision dates.

---

> **Understand the machine model. Test every assumption in code. Explain every line without guessing.**
