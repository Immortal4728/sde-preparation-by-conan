# 🎯 Exercises 05 — Exceptions & Context Managers

1. Predict exact output:
   ```python
   def f():
       try:
           return 1
       except Exception:
           return 2
       else:
           return 3
       finally:
           return 4
   print(f())
   ```
2. Build a custom Context Manager `TempSuppress(*exc_types)` whose `__exit__` returns `True` when a matching exception occurs so it cleanly suppresses only those types.

