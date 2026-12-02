# 01 — Java Execution, Bytecode, JDK, JRE & JVM

> Java is neither purely compiled like C++ nor purely interpreted like classic scripts—it compiles to **platform-independent bytecode** and executes inside a **platform-specific JVM** that optimizes hot code to native machine instructions at runtime.

---

## 1. What It Is & Why It Exists

In C/C++, compiling on Windows produces a Windows `.exe` tied to that OS and CPU architecture. Java solved this portability problem ("Write Once, Run Anywhere") by introducing an intermediate virtual instruction set called **bytecode** (`.class` files).

- **JDK (Java Development Kit):** Complete developer toolkit — includes `javac` (compiler), debugger, `jar`, and the JRE.
- **JRE (Java Runtime Environment):** Runtime environment required to execute Java programs — includes the JVM and core class libraries (`java.lang`, `java.util`, etc.). *(Note: Since Java 11, Oracle ships the JDK as the primary distribution rather than standalone public JRE installers).*
- **JVM (Java Virtual Machine):** The runtime engine that loads `.class` bytecode, verifies safety, manages runtime memory (Stack, Heap, Metaspace), runs Garbage Collection, and executes code.

> **Core Distinction:** **Java bytecode is platform-independent; the JVM itself is platform-dependent.** A Linux JVM translates the exact same `App.class` file into Linux native calls, while a Windows JVM translates it for Windows.

---

## 2. Execution Pipeline (Mental Model)

```text
  [ Main.java ]          Human-readable source code
        │
        ▼  javac Main.java   (Compile Time: checks syntax & static types)
  [ Main.class ]         Bytecode (portable virtual instructions)
        │
        ▼  java Main         (Runtime: launches JVM)
┌────────────────────────────────────────────────────────────────────┐
│                    JVM (Java Virtual Machine)                      │
│                                                                    │
│  1. ClassLoader       ──► Loads Main.class & referenced classes    │
│  2. Bytecode Verifier ──► Checks type safety & stack integrity     │
│  3. Execution Engine:                                              │
│     ├── Interpreter   ──► Starts executing bytecode immediately    │
│     └── JIT Compiler  ──► Compiles frequently run ("hot") methods  │
│                           directly to native CPU machine code      │
└────────────────────────────────────────────────────────────────────┘
```

### Why Both an Interpreter AND a JIT Compiler?
- **Interpreter alone** starts instantly, **but** re-interpreting a loop 10,000,000 times is slow.
- **AOT (Ahead-of-Time) full compilation** delays startup and cannot optimize based on live runtime behavior.
- **Hybrid (Interpreter + JIT):** The Interpreter starts fast; the **JIT (Just-In-Time) Compiler** watches execution counters, finds hot loops/methods, and compiles them into cached **native machine code**—applying optimizations like method inlining and dead-code elimination.

---

## 3. Rules, Constraints & Common Mistakes

| Mistake / Misconception | Reality |
|---|---|
| Running `java Main.java` vs `javac Main.java && java Main` | Since Java 11, `java SingleFile.java` works directly in memory for single-file experiments, while `javac` writes `.class` files to disk for multi-file builds. |
| Running `java Main.class` | **Fails!** Pass the **class name** (`java Main`), not the filename (`Main.class`). |
| Calling `javac` without `main` method | `javac` compiles classes *without* `main()` cleanly—it is a valid class! Only `java ClassName` requires `public static void main(String[] args)` (or instance `void main()` in newer Java 21+ preview/standard launcher rules; stick to standard `public static void main(String[] args)` in interviews). |
| Thinking "Java is slow because it's interpreted" | Outdated myth—JIT compilation compiles hot paths into native machine code at runtime. |

---

## 4. Inspecting Bytecode Yourself (Experiment)

Create a minimal `Demo.java` from a blank editor:

```java
public class Demo {
    public static int add(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        System.out.println(add(3, 5));
    }
}
```

Run in your terminal:
```bash
javac Demo.java
javap -c Demo
```
Observe the `add` bytecode (`iload_0`, `iload_1`, `iadd`, `ireturn`). That stack-based bytecode is what the JVM runs regardless of OS.

---

## 5. Interview Relevance

Interviewers rarely ask for textbook definitions of JDK/JRE/JVM anymore, **but** they expect you to explain:
1. Why `.class` files run across Windows/Linux without recompiling (bytecode vs platform-specific JVM).
2. Why Java starts via an Interpreter and speeds up over time via **JIT** (and why cold-start latency happens in serverless/microservices before JIT warms up).
3. What the **Bytecode Verifier** protects against (invalid memory jumps, stack underflow/overflow).

---

## 🏆 Mastery Criteria

- [ ] Draw the `Source → javac → Bytecode → ClassLoader → Verifier → Interpreter/JIT` pipeline without notes.
- [ ] Explain why Java is platform-independent while the JVM is platform-dependent.
- [ ] Compile a `.java` file and inspect its bytecode using `javap -c`.

---

**Next:** [02 — Primitive Types, Variables & Pass-by-Value](./02-types-variables-and-pass-by-value.md)

