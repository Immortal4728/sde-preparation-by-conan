# ✅ Solutions — 03 Memory & Copying

1. `orig` is **`[[99, 2], [3, 4]]`** (inner list `[1, 2]` is shared via shallow slice `orig[:]`), while `s` is **`[[99, 2], [3, 4], [5, 6]]`** (outer `append` only modifies `s`!).
2. Use `stack = [start]; visited = {start}` and pop/push neighbors inside `while stack:` ($O(V + E)$ with zero call-stack depth!).

