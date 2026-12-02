# ✅ Solutions — 05–08 Security, Microservices & Git

1. Passwords need a **salted slow one-way hash (`BCrypt`)** to defeat offline brute-force if the DB leaks; JWTs only need fast cryptographic **signature verification** (not slow KDF per API call!). On password reset, store a `passwordChangedAt` / `tokenVersion` check or blacklist active `jti`s in Redis until their 15m TTL expires.
2. **Transactional Outbox Pattern:** Save the domain row AND an `outbox_event` row inside the **same Postgres transaction**, then publish to Kafka asynchronously from the outbox table!
3. **`git revert abc123`** — safely creates a new commit undoing `abc123` without rewriting shared commit history for teammates.

