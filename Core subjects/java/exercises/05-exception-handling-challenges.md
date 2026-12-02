# 🎯 Exercises 05 — Exception Handling

> Solve before checking [Exception Handling Solutions](./solutions/05-exception-handling-solutions.md).

---

## Challenge 1 — Execution Order Trace
Predict the exact output:
```java
public class TryTrace {
    static int compute() {
        int val = 10;
        try {
            val += 5;
            return val;
        } finally {
            val += 100;
            System.out.print("F:" + val + " ");
        }
    }

    public static void main(String[] args) {
        System.out.println("M:" + compute());
    }
}
```

## Challenge 2 — Blank-Editor Refactor
Refactor this unsafe legacy method using `try-with-resources` and a custom unchecked `DataLoadException` that preserves the original cause:
```java
public String loadFirstLine(String filePath) {
    BufferedReader br = null;
    try {
        br = new BufferedReader(new FileReader(filePath));
        return br.readLine();
    } catch (Exception e) {
        return null; // Swallows error!
    } finally {
        try { br.close(); } catch (Exception ignored) {} // Can throw NPE if FileReader failed!
    }
}
```

