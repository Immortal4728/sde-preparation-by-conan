# 🐍 Python (SDE-1 Preparation)

You don't learn Python for interviews by writing scripts without understanding **references, mutability, the GIL, generators, or how `dict` and `list` work under the hood.**
You learn Python by **building the mental model of CPython object references, testing assumptions in a blank editor, breaking tricky edge cases, and explaining *why* the code behaved that way.**

**A curated, depth-first Python preparation guide for SDE-1 technical interviews, DSA execution in Python, and backend foundations.**

---

## 🧠 Learning Philosophy & Method

```text
Mental Model → Blank Editor Code → Run (`python`) → Observe Behavior → Break & Debug → Trace References → Exercises
```

1. **Read the Mental Model** (understand object references, mutability, namespaces, and CPython execution).
2. **Close the file** and run minimal experiments in a blank `.py` script.
3. **Break it intentionally** (mutable default args, shallow copy bugs, late-binding closures, `is` vs `==`, CPU threads hitting the GIL).
4. **Complete the Mastery Checklist** without notes before advancing.

---

## 🗺️ The 8-Module Roadmap

| Module | Topic | Priority | Status |
|---|---|---|---|
| 01 | [Python Fundamentals](./01-fundamentals/README.md) | Foundation | ✅ Ready |
| 02 | [Object-Oriented Python & MRO](./02-oop/README.md) | **High** | ✅ Ready |
| 03 | [Memory, GC & Copying](./03-memory-and-runtime/README.md) | **High** | ✅ Ready |
| 04 | [Built-in Data Structures & Internals](./04-data-structures/README.md) | **Critical** | ✅ Ready |
| 05 | [Exceptions & Context Managers](./05-exception-handling-and-context-managers/README.md) | Core | ✅ Ready |
| 06 | [Iterators, Generators & Decorators](./06-iterators-generators-and-decorators/README.md) | **High** | ✅ Ready |
| 07 | [Concurrency, GIL & Asyncio](./07-concurrency-and-gil/README.md) | **High** | ✅ Ready |
| 08 | [File I/O & Modern Pythonic Idioms](./08-io-and-modern-python/README.md) | Core | ✅ Ready |

Supporting directories:
- `exercises/` — Output prediction, bug hunting, and blank-editor coding challenges (with separate `solutions/`).
- `debugging-lab/` — Hands-on experiments exposing real Python traps (`[]` default arg, GIL contention, late-binding closures).
- [optional-topics/](./optional-topics/README.md) — Concise reference (Metaclasses overview, Slots, Virtual Environments).

See [ROADMAP.md](./ROADMAP.md) and [PROGRESS.md](./PROGRESS.md) to track mastery.

