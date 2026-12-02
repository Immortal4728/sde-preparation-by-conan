# 🧪 Debugging Lab 04 — Java Language Experiments

---

## Experiment 1: Integer Cache Boundary (`127` vs `128`)
1. Compare `Integer a = 127; Integer b = 127;` with `==` and `.equals()`.
2. Repeat with `128`. Observe why `128 == 128` prints `false`!
3. Also test `Integer.valueOf(100) == new Integer(100)` (deprecated constructor) vs `Integer.valueOf(100)`.

## Experiment 2: Breaking `HashSet` with Missing `hashCode()`
1. Create class `Key { int id; Key(int id) { this.id = id; } }`.
2. Override **only** `equals(Object o)`—leave `hashCode()` un-overridden!
3. Add `new Key(1)` to a `HashSet<Key>`, then print `set.contains(new Key(1))` and `set.size()` after adding another `new Key(1)`.
4. Now add `@Override public int hashCode() { return Objects.hash(id); }` and observe both fix immediately!

## Experiment 3: Null Unboxing Trap
1. Create a `Map<String, Integer> scores = new HashMap<>();`.
2. Write `int score = scores.get("alice");` and run it. Read the exact stack trace (`Integer.intValue()` NPE) and fix it using `scores.getOrDefault("alice", 0)`.

## Experiment 4: Inspecting Type Erasure with `javap`
Compile a class with `List<String> list = new ArrayList<>(); list.add("hi"); String s = list.get(0);` and run `javap -c`—observe the `checkcast java/lang/String` inserted by the compiler!

