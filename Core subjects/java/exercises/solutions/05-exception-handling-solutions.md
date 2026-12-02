# ✅ Solutions & Reasoning — 05 Exception Handling

---

## Challenge 1
- **Output:** `F:115 M:15`
- **Reasoning:** At `return val;` inside `try`, Java evaluates the return expression (`15`) and saves it for the return slot *before* running `finally`. `finally` then increments local variable `val` to `115` and prints `F:115 `, **but does NOT alter the already-saved return value `15`** (unless `finally` itself executes its own `return`)!

## Challenge 2 — Clean Refactor
```java
class DataLoadException extends RuntimeException {
    public DataLoadException(String message, Throwable cause) { super(message, cause); }
}

public String loadFirstLine(Path filePath) {
    try (BufferedReader br = Files.newBufferedReader(filePath)) {
        return br.readLine();
    } catch (IOException e) {
        throw new DataLoadException("Failed reading file: " + filePath, e);
    }
}
```

