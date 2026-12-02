# 🗺️ SDE-1 Java Curriculum Roadmap & Scope

> **Strict Scope Rule:** Every topic here exists because it directly helps you crack SDE-1 interviews, write bug-free DSA/backend Java, or debug real production failures.

---

## 📚 Curated Modules

### Module 01 — [Java Fundamentals](./01-fundamentals/)
- Source code execution (`javac`, bytecode, JDK vs JRE vs JVM)
- Primitive vs reference types, initialization, type conversion & casting
- Operators, control flow, methods, **pass-by-value** mechanics
- Arrays, method overloading, variable scope, varargs
- `String`, **immutability**, String Pool fundamentals, `StringBuilder`

### Module 02 — Object-Oriented Programming (`02-oop/` — High Priority)
- Classes, objects, object creation lifecycle, constructors, overloading, `this()` chaining
- Object references, passing objects to methods, arrays of objects
- `this`, `static`, instance vs class members
- Inheritance, `super`, method overriding, `toString()`
- Encapsulation, access modifiers, abstraction, interfaces
- Polymorphism, runtime polymorphism, dynamic method dispatch
- Composition and aggregation

### Module 03 — JVM & Memory Fundamentals (`03-jvm-and-memory/` — High Priority)
- Practical JVM architecture, class loading, class & static initialization
- Stack vs Heap, stack frames, local variables & references, object lifecycle
- Metaspace (conceptual), Garbage Collection & reachability
- `StackOverflowError` vs `OutOfMemoryError`, JIT compilation basics

### Module 04 — Important Java Language Concepts (`04-java-language/`)
- Wrapper classes, autoboxing/unboxing, parsing vs conversion
- `==` vs `.equals()`, `equals()` & `hashCode()` contract
- `final`, `instanceof`, `enum`, useful nested classes
- Generics, type erasure, basic annotations

### Module 05 — Exception Handling (`05-exception-handling/`)
- `Throwable` hierarchy, checked vs unchecked exceptions
- `try`, `catch`, `finally`, `throw` vs `throws`, propagation
- Custom exceptions, `try-with-resources`, common mistakes

### Module 06 — Java Collections Framework (`06-collections/` — Critical)
- Hierarchy, `Iterable` & `Iterator`
- `List` (`ArrayList`, `LinkedList`)
- `Set` (`HashSet`, `LinkedHashSet`, `TreeSet`)
- `Queue` / `Deque` (`PriorityQueue`)
- `Map` (`HashMap`, `LinkedHashMap`, `TreeMap`)
- `Comparable` vs `Comparator`, Generics in Collections
- Deep focus on internal working, time/memory trade-offs, collisions, resizing, `equals()`/`hashCode()`

### Module 07 — Multithreading & Concurrency (`07-concurrency/` — High Priority)
- Process vs thread, thread lifecycle, `Runnable`, `Callable`, `start()` vs `run()`
- Race conditions, critical sections, `synchronized`, `Lock`, `volatile`, thread safety
- Deadlocks, inter-thread communication (`wait`/`notify`), `ExecutorService`, `Future`
- Concurrent collections (`ConcurrentHashMap`), Atomic variables

### Module 08 — Java I/O Fundamentals (`08-io/` — Concise)
- `File` / `Path`, reading & writing files, buffered I/O
- Byte streams vs character streams, `try-with-resources`, basic NIO concepts

### Module 09 — Modern Java Features (`09-modern-java/`)
- Lambdas, functional interfaces, method references
- Stream API (`map`, `filter`, `reduce`, `collect`), `Optional`
- `java.time` Date & Time API, `record` basics

---

## 🚫 Explicitly Excluded (Repository Anti-Bloat Rules)

These will **NOT** be added to keep focus 100% on SDE-1 competence:
- College-only syllabus filler & repetitive beginner game/menu programs
- GUI frameworks: Applets, AWT, Swing, JavaFX
- Obsolete APIs (`Vector`, `Hashtable`, `Enumeration`, legacy `Date`/`Calendar` deep dives)
- Advanced reflection internals, JNI, bytecode engineering, compiler writing
- Deep GC algorithm flag tuning (`-XX:` micro-optimizations beyond SDE-1)
- Enterprise frameworks (Spring/Spring Boot/Hibernate belong in a dedicated Backend repository)

