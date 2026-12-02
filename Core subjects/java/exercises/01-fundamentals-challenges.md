# 🎯 Exercises 01 — Java Fundamentals (Blank-Editor Challenges)

> Solve every challenge on paper or in a blank `.java` file **before** checking [the reference notes](./solutions/01-fundamentals-solutions.md).

---

## Part A: Code-Output Prediction & Manual Execution Tracing

### Challenge 1 — Type Promotion & Casting
Predict whether each block compiles, and if so, trace the exact output:
```java
// Snippet A
byte x = 50;
byte y = 40;
byte z = x + y;
System.out.println(z);

// Snippet B
char ch = 'A';
ch++;
System.out.println(ch + " " + (ch + 1));
```

### Challenge 2 — Stack & Heap Trace
Draw the Stack frames and Heap state at every line and predict the output:
```java
public class TraceChallenge {
    public static void main(String[] args) {
        int[] nums = {10, 20, 30};
        String tag = "start";
        process(nums, tag);
        System.out.println(nums[0] + " " + nums[1] + " " + tag);
    }

    static void process(int[] arr, String s) {
        arr[0] = 99;
        s = s.toUpperCase();
        arr = new int[]{1, 2, 3};
        arr[1] = 777;
    }
}
```

### Challenge 3 — Compilation & Runtime Spot-the-Bug
Why does this snippet fail or behave unexpectedly? Fix it cleanly:
```java
public class BugHunt {
    public static void main(String[] args) {
        String role = args.length > 0 ? args[0] : null;
        if (role.equals("ADMIN")) {
            System.out.println("Access granted");
        }
    }
}
```

---

## Part B: Blank-Editor Implementation Tasks

### Task 1 — Safe Range Midpoint & Overflow Guard
Write a method `int safeAverage(int a, int b)` that computes the floor average of two large non-negative `int`s (such as `2_000_000_000` and `2_100_000_000`) **without overflowing** and **without converting to `long`**.

### Task 2 — Run-Length String Compression (`StringBuilder`)
From a blank editor, write `String compress(String input)`:
- Input: `"aaabbc"` $\rightarrow$ `"a3b2c1"`
- Edge cases: `null` input, empty string `""`, single character `"x"`.
- Must run in $O(N)$ time and $O(N)$ space (no `String +=` inside loops!).

### Task 3 — In-Place Array Reverse (Without Extra Array)
Write `void reverse(int[] arr, int left, int right)` that reverses a subarray in-place using two pointers, handling `null` or invalid bounds safely.

