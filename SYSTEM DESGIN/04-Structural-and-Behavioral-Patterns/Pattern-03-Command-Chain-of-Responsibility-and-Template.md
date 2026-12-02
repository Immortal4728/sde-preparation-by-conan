# Pattern 3: Command, Chain of Responsibility & Template

> Master the 3 classic pipeline & action patterns used in **Logging Frameworks, ATM Cash Dispensers, Text Editor Undo/Redo, and Data Pipelines.**

---

## Core Technical Intuition

### 1. Chain of Responsibility (CoR) — Sequential Handler Pipeline
- **Idea:** Pass a request down a linked chain of handlers (`H1 -> H2 -> H3`). Each handler either processes it, enriches it, rejects it, or passes it to `next`!
- **Top LLD Uses:**
  - **ATM Cash Dispenser:** `2000Handler -> 500Handler -> 100Handler` (each dispenses max notes possible and forwards remainder!).
  - **Logging Framework:** `InfoLogger -> DebugLogger -> ErrorLogger`!
  - **API Auth/Middleware Pipeline:** `RateLimitFilter -> AuthFilter -> ValidationFilter`.

### 2. Command Pattern — Encapsulating Actions + Undo/Redo
- **Idea:** Turn an action (`LightOn`, `InsertText`) into an **object** implementing `execute()` and `undo()`. Push executed commands onto a `Stack<Command>` for instant **Undo/Redo**!
- **Top LLD Uses:** Text Editor Undo/Redo, Smart Home Remote, Job Queues / Task Schedulers.

### 3. Template Method — Fixed Skeleton, Customizable Steps
- **Idea:** `abstract class DataExporter` defines `public final void export() { read(); parse(); write(); }`. Subclasses (`CsvExporter`, `JsonExporter`) only override `parse()`.
- *(Brief bonus concepts: **Iterator** provides uniform `.hasNext()/.next()` traversal over custom collections; **Mediator** centralizes N-to-N chat/air-traffic communication through 1 hub).*

---

## ☕ Standard Java Code Templates

### 1. Chain of Responsibility (ATM Dispenser / Logger)
```java
abstract class CashHandler {
    protected CashHandler next;
    public CashHandler setNext(CashHandler next) { this.next = next; return next; }
    public abstract void dispense(int amount);
}

class NoteHandler extends CashHandler {
    private final int denomination;
    NoteHandler(int denomination) { this.denomination = denomination; }

    public void dispense(int amount) {
        int count = amount / denomination;
        int rem = amount % denomination;
        if (count > 0) System.out.println("Dispense " + count + " x " + denomination);
        if (rem > 0 && next != null) next.dispense(rem);
    }
}
```

### 2. Command Pattern (Undo Stack)
```java
interface Command { void execute(); void undo(); }

class EditorInvoker {
    private final Deque<Command> history = new ArrayDeque<>();
    public void run(Command cmd) { cmd.execute(); history.push(cmd); }
    public void undoLast()       { if (!history.isEmpty()) history.pop().undo(); }
}
```

---

## 🛑 Important Pattern Boundaries

| Question | Answer |
|----------|--------|
| **Template Method vs Strategy?** | **Template Method** uses **Inheritance** (fixed skeleton steps overridden by subclasses); **Strategy** uses **Composition** (swaps the *entire* algorithm via interface!). |
| **Chain of Responsibility vs Decorator?** | **Decorator** wraps to *add* behavior to every layer (all execute); **CoR** passes down a chain where handlers can *stop/short-circuit* or selectively handle! |

---

## 🎯 Question Progression

1. **Core:** Implement an **ATM Cash Dispenser** (`2000 -> 500 -> 100`) using **Chain of Responsibility**.
2. **Core:** Implement a simple **Text Editor** supporting `type(word)` and `undo()` using **Command Pattern**.
3. **Core:** Contrast **Template Method** vs **Strategy** cleanly.

---

## 🏆 Mastery Criteria

- [ ] Implement Chain of Responsibility (ATM/Logger) and Command (Undo stack) cleanly.
- [ ] Explain Template Method vs Strategy and CoR vs Decorator.

---

## ➡️ Next Step

Move to **[Section 05: Machine Coding Case Studies](../05-Machine-Coding-Problems/README.md)** to apply all these patterns to real SDE-1 interview problems!

