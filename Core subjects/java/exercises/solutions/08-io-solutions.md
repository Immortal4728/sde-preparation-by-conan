# ✅ Solutions & Reasoning — 08 Java I/O

---

## Challenge 1 — Streaming Log Analyzer
```java
static Map<String, Integer> countLogLevels(Path logFile) throws IOException {
    Map<String, Integer> counts = new HashMap<>();
    try (BufferedReader br = Files.newBufferedReader(logFile, StandardCharsets.UTF_8)) {
        String line;
        while ((line = br.readLine()) != null) {
            int space = line.indexOf(' ');
            String level = (space > 0) ? line.substring(0, space) : line;
            counts.merge(level, 1, Integer::sum);
        }
    }
    return counts;
}
```

## Challenge 2 — Binary Copy
- Using `Reader`/`Writer` on binary `.png` bytes decodes/re-encodes bytes as characters and corrupts invalid UTF-8 byte sequences! Always copy binary files with raw byte streams (`InputStream` / `OutputStream` or `Files.copy`).

