# 🧪 Debugging Lab 04 — Data Structures Experiments

1. **Benchmark `list.pop(0)` vs `deque.popleft()`:** Insert `100_000` elements and pop from index `0` in a loop—compare runtime using `time.perf_counter()`.
2. **`list.sort()` Trap:** Run `x = [3, 1, 2].sort(); print(x)` and observe `None`.
3. **Mutating a `dict` During Iteration:** Loop `for k in d:` and `del d[k]`—observe `RuntimeError: dictionary changed size during iteration`. Fix by iterating `list(d.keys())` or using a dict comprehension!

