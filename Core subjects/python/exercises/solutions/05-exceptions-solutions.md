# ✅ Solutions — 05 Exceptions & Context Managers

1. **`4`** — `finally` always runs before leaving `f()`, overriding the pending `return 1`. (`else` does not run when `try` already hit `return 1`, and even if it did, `finally` still overrides!).
2. ```python
   class TempSuppress:
       def __init__(self, *excs): self.excs = excs
       def __enter__(self): return self
       def __exit__(self, exc_type, exc_val, exc_tb):
           return exc_type is not None and issubclass(exc_type, self.excs)
   ```

