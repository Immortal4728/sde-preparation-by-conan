# ✅ Solutions — 08 File I/O & Modern Python

1. ```python
   import json
   from pathlib import Path

   def iter_500_errors(path: Path):
       with path.open("r", encoding="utf-8") as f:
           for line in f:
               record = json.loads(line)
               if record.get("status") == 500:
                   yield record
   ```
2. `scores_map = dict(zip(names, scores, strict=True))`

