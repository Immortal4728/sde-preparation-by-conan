# Pattern 2: Web Attacks, Auth (OAuth2 / JWT) & CORS

> Defend web applications against the OWASP classics (**SQLi, XSS, CSRF, MITM, DDoS**) and explain **JWT, OAuth 2.0, and CORS** accurately.

---

## Core Technical Intuition

### 1. Common Attacks & Exact Defenses
| Attack | How It Works | Exact Prevention |
|--------|-------------|------------------|
| **SQL Injection (SQLi)** | Untrusted input alters SQL structure (`' OR 1=1 --`) | **Parameterized Queries / Prepared Statements** (never string concat SQL!) |
| **XSS (Cross-Site Scripting)** | Attacker injects malicious `<script>` into page/DB to steal cookies/tokens | **Output Escaping/Encoding**, CSP headers, `HttpOnly` cookies |
| **CSRF (Cross-Site Request Forgery)** | Malicious site tricks browser into sending an authenticated cookie to your bank | **CSRF Tokens** + **`SameSite=Strict/Lax`** cookies |
| **MITM (Man-in-the-Middle)** | Attacker intercepts/alters unencrypted traffic on Wi-Fi | **HTTPS / TLS** + HSTS |
| **DDoS** | Floods server bandwidth/CPU with botnet traffic | **Rate Limiting**, CDN/Anycast absorption, WAF |
| **DNS Spoofing** | Poisoning DNS cache to redirect `bank.com` to attacker IP | **DNSSEC** (cryptographic DNS signatures) + HTTPS cert verification |

### 2. OAuth 2.0 & JWT (Token-Based Auth)
- **OAuth 2.0:** Authorization delegation protocol (*"Log in with Google"* — app gets an **Access Token** without ever seeing your Google password!).
- **JWT (JSON Web Token):** Stateless self-contained token: **`Header.Payload.Signature`** (Base64URL-encoded JSON + HMAC/RSA signature).
  - *Crucial Trap:* Payload is **Base64-encoded, NOT encrypted!** Never store secrets/passwords in JWT payload—the Signature only guarantees **tamper-resistance**, not secrecy!

### 3. CORS (Cross-Origin Resource Sharing) & Same-Origin Policy (SOP)
- **Same-Origin Policy:** Browsers block JS on `https://a.com` from reading responses from `https://api.b.com` (different **Scheme, Host, or Port**).
- **CORS:** Server explicitly opts in via response headers (`Access-Control-Allow-Origin: https://a.com`). Non-simple requests (`PUT`, `DELETE`, `Authorization` header) trigger a browser **`OPTIONS` Preflight** check first!

---

## 🎯 Question Progression

1. **Foundation:** Contrast **XSS** vs **CSRF** and state the exact defense for each.
2. **Core:** Is a **JWT** encrypted by default? Why can anyone decode its payload, and what prevents someone from faking `role: "ADMIN"`? *(Signature verification!).*
3. **Core:** Why does Postman work fine on an API while Chrome throws a **CORS Error**? *(CORS is enforced by **browsers**, not curl/Postman!).*

---

## 🏆 Mastery Criteria

- [ ] Explain SQLi, XSS, CSRF, MITM, DDoS, and DNS Spoofing with exact mitigations.
- [ ] Explain OAuth 2.0, JWT structure/signing, and CORS preflight clearly.

---

## ➡️ Next Step

Move to **[Interview Execution](../interview-execution/README.md)** to drill the Top 15 CN Interview Questions!

