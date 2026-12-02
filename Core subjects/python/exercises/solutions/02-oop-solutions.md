# ✅ Solutions — 02 OOP

1. `D.__mro__ = (D, B, C, A, object)`. `D().f()` returns **`"BCA"`** (`B` calls `super().f()` $\rightarrow$ `C`, `C` calls `super().f()` $\rightarrow$ `A`!).
2. ```python
   @dataclass(frozen=True)
   class Money:
       amount_cents: int
       currency: str
       def __post_init__(self):
           if self.amount_cents < 0:
               raise ValueError("Amount cannot be negative")
   ```

