# 01 — Security Filter Chain, Passwords & RBAC

---

## 1. How Spring Security Works (`SecurityFilterChain`)

Spring Security runs as a **chain of Servlet Filters** *before* `DispatcherServlet`:
1. Request arrives $\rightarrow$ `SecurityContextHolder` (ThreadLocal) starts empty.
2. Your custom `JwtAuthFilter` (extending `OncePerRequestFilter`) validates the token and sets `Authentication` into `SecurityContextHolder`.
3. `AuthorizationFilter` checks URL rules (`requestMatchers("/api/admin/**").hasRole("ADMIN")`) and method security (`@PreAuthorize("hasRole('ADMIN')")`).
4. Request reaches Controller (always cleared after response so ThreadPool reuse never leaks auth to the next request!).

### Crucial Stateless REST Config
- **Disable Session (`SessionCreationPolicy.STATELESS`):** Server creates zero `HttpSession`s—scales horizontally behind Load Balancers!
- **Disable CSRF ONLY if stateless `Authorization: Bearer <jwt>` headers are used** (never disable CSRF if auth relies on browser Cookies!).
- **Configure CORS** explicitly on `SecurityFilterChain` so `OPTIONS` preflight requests succeed cleanly.

---

## 2. Password Hashing (`BCrypt`)

- **Never encrypt passwords** (encryption is reversible!) and **never use raw SHA-256** (too fast—GPUs crack billions/sec!).
- Always use **`BCryptPasswordEncoder`** (or Argon2): automatically generates a unique random **Salt** per user (defeats Rainbow Tables!) and has a configurable **work factor** (deliberately slow against brute force!).

---

## 🏆 Mastery Criteria

- [ ] Explain why Spring Security uses Servlet Filters (`OncePerRequestFilter`) + `SecurityContextHolder`.
- [ ] Explain why `BCrypt` beats raw SHA-256 and when CSRF can/cannot be disabled.

---

**Next:** [02 — JWT Auth, Refresh Tokens & OAuth 2.0](./02-jwt-authentication-and-refresh-tokens.md)

