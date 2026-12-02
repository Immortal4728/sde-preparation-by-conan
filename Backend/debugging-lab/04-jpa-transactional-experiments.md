# 🧪 Debugging Lab 04 — JPA & `@Transactional` Experiments

1. **Observing N+1 SQL Queries:** Turn on `spring.jpa.show-sql=true`, load 10 `Author`s and loop `author.getBooks().size()`. Count the 11 SQL `SELECT` queries in the console! Fix with `JOIN FETCH` and confirm **1** SQL query!
2. **Checked Exception Rollback Bug:** Throw `new IOException("fail")` inside `@Transactional` without `rollbackFor`—verify in the DB that inserted rows **STILL COMMITTED**! Then add `rollbackFor = Exception.class` and confirm full rollback.
3. **`LazyInitializationException`:** Return a JPA `Entity` directly from a `@RestController` with `spring.jpa.open-in-view=false` and watch Jackson trigger `LazyInitializationException` when accessing a `LAZY` child list! Fix with a DTO projection.

