# 02 — JWT Authentication, Refresh Tokens & OAuth 2.0

---

## 1. Stateless JWT Flow (`Header.Payload.Signature`)

```text
1. Login (POST /auth/login) ──► Verify BCrypt password ──► Return short Access JWT (15m) + Refresh Token (7d)
2. Protected API Call       ──► Header: `Authorization: Bearer <access_jwt>`
3. JwtAuthFilter            ──► Verify Signature & Expiry ──► Populate SecurityContextHolder
```
- **Remember:** JWT Payload is **Base64URL-encoded, NOT encrypted!** Never store sensitive secrets inside claims.

---

## 2. Refresh Tokens & Revoking a "Stateless" JWT

- **Why two tokens?** If an Access JWT lasts 30 days and gets stolen, an attacker has access for 30 days! Keep Access JWT short (**10–15 min**) and store a revocable **Refresh Token** (`HttpOnly` cookie / DB / Redis) to issue new Access tokens.
- **How to Revoke / Force Logout Immediately:** Keep a lightweight **Redis Blacklist** (`SET jti:<tokenId> 1 EX remainingTTL`) or `tokenVersion` check when immediate logout/password reset revocation is required!

---

## 3. OAuth 2.0 Overview ("Login with Google")

- **Authorization Code Flow (with PKCE):** User authenticates on Google $\rightarrow$ Google redirects back with a temporary `code` $\rightarrow$ Backend exchanges `(code + client_secret)` server-to-server with Google for Access/ID Token $\rightarrow$ Backend issues its own app JWT!

---

## 🏆 Mastery Criteria

- [ ] Trace Access JWT + Refresh Token flow and explain how to revoke a stolen JWT before expiry.
- [ ] Explain why OAuth 2.0 exchanges an authorization `code` server-side instead of returning tokens in URL hashes.

---

**Next:** [Module 06 — Testing, Redis Caching & Async](../06-testing-caching-and-async/README.md)

