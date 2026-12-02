# 🧪 Debugging Lab 06 — Collections Experiments

---

## Experiment 1: Mutating a Key Inside a `HashMap`
1. Create a mutable `class Student { String name; ... }` with proper `equals()` and `hashCode()` based on `name`.
2. Put `Student s = new Student("Alice"); map.put(s, 100);`.
3. Mutate `s.name = "Bob";`.
4. Print `map.get(s)` and `map.get(new Student("Alice"))`—observe why **both** return `null` even though `map.size()` is still `1`!

## Experiment 2: Forcing `ConcurrentModificationException`
1. Create an `ArrayList` of 5 integers and remove even numbers inside a `for (Integer x : list)` loop.
2. Observe `ConcurrentModificationException` in the stack trace.
3. Fix it using `list.removeIf(x -> x % 2 == 0)` and also via `Iterator.remove()`.

## Experiment 3: Integer Subtraction Overflow in `Comparator`
1. Sort `int[][] pts` or `Integer[] arr = {Integer.MIN_VALUE, 100}` using `(a, b) -> a - b`.
2. Observe the wrong sort order caused by `Integer.MIN_VALUE - 100` overflowing positive!
3. Fix with `Integer.compare(a, b)`.

## Experiment 4: `PriorityQueue` Iteration vs. Polling
Insert `{5, 1, 9, 3, 7}` into a `PriorityQueue<Integer>`. Print via `for-each` vs a `while (!pq.isEmpty()) pq.poll()` loop—verify why `for-each` prints heap array order instead of sorted order!

