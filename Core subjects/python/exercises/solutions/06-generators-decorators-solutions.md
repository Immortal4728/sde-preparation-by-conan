# ✅ Solutions — 06 Generators & Decorators

1. ```python
   def chunked(it, size):
       buf = []
       for item in it:
           buf.append(item)
           if len(buf) == size:
               yield buf
               buf = []
       if buf:
           yield buf
   ```
2. ```python
   from functools import wraps
   def retry(max_attempts=3):
       def decorator(func):
           @wraps(func)
           def wrapper(*args, **kwargs):
               for attempt in range(max_attempts):
                   try:
                       return func(*args, **kwargs)
                   except Exception:
                       if attempt == max_attempts - 1:
                           raise
           return wrapper
       return decorator
   ```

