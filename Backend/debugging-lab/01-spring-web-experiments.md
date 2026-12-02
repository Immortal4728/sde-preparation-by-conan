# 🧪 Debugging Lab 01 — Spring Core & Web Experiments

1. **Breaking Singleton Statefulness:** Add `private int counter = 0;` inside a `@RestController` or `@Service`, hit it from 20 concurrent requests (`curl` loop), and observe unpredictable lost/corrupted counts—proving Spring singletons MUST stay stateless!
2. **Breaking Self-Invocation Proxy:** Put `@Async` or `@Transactional` on `helper()`, call `this.helper()` inside `run()`, and inspect `this.getClass().getName()` vs the injected bean's class name (`$$SpringCGLIB$$`!).
3. **Validating `ResponseEntity` + `@Valid`:** Send invalid JSON to a `@Valid` endpoint *with* vs *without* `@RestControllerAdvice` and compare the error payloads.

