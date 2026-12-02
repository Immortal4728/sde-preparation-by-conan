# 🔐 Module 05: Spring Security, JWT & OAuth 2.0

> Understand how Spring Security intercepts every request **before it hits your Controller** (`SecurityFilterChain`), hashes passwords safely (`BCrypt`), and handles **Stateless JWT + Refresh Token** authentication.

---

## 🗺️ Module Structure

| Document | Focus | Key Question |
|---|---|---|
| [01 — Security Filter Chain & Passwords](./01-spring-security-filter-chain-and-passwords.md) | `SecurityFilterChain`, `OncePerRequestFilter`, `BCryptPasswordEncoder`, Stateless sessions, RBAC, CORS/CSRF | *"Why is `BCrypt` deliberately slow, and why do stateless JWT APIs disable CSRF?"* |
| [02 — JWT Auth, Refresh Tokens & OAuth 2.0](./02-jwt-authentication-and-refresh-tokens.md) | `Header.Payload.Signature`, `JwtAuthFilter`, Access vs Refresh tokens, Revocation, OAuth 2.0 flow | *"How do you log out / revoke a stateless JWT before it expires?"* |

