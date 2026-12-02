# 🎯 Exercises 05–08 — Security, Caching & Microservices

> Solve before checking [Solutions](./solutions/05-security-microservices-solutions.md).

1. **Auth Design:** Why should `BCrypt` be used for password hashing while `HMAC-SHA256` / `RSA` is used for JWT signatures? What happens if a user changes their password while their old 15-minute JWT is still valid?
2. **Resilience Trace:** Order Service updates Postgres, then calls `kafkaTemplate.send("orders", evt)`. The network blips and `kafkaTemplate.send()` fails after Postgres committed! What pattern prevents this data drift?
3. **Git Question:** You pushed a buggy commit `abc123` to shared `main` yesterday, and 4 teammates already pulled it. Should you run `git reset --hard` + force push, or `git revert abc123`?

