# Pattern 1: Stateless Scaling, Load Balancers & CDN

> Scale app servers horizontally by stripping state out of them (**Stateless**), distributing requests via **Load Balancers**, and pushing static content to the **CDN edge**.

---

## 🔍 Beginner Audit: Why Adding a 2nd Server Breaks Stateful Login!

- ❌ **Stateful Server (`HttpSession` in local RAM):** User logs in on Server 1. Next request hits Server 2 $\rightarrow$ Server 2 has no session $\rightarrow$ **User randomly logged out!**
- ✅ **Stateless Server:** Store session state externally in **Redis** or inside a signed **JWT**. Any server behind the Load Balancer can handle any request!

---

## Core Technical Intuition — L4 vs. L7 Load Balancing & CDN

```text
User ──► [ CDN Edge ] (Serves images/JS/HTML in ~10ms; shields Origin!)
              │ (Dynamic API calls only)
              ▼
       [ L7 Load Balancer ] (Nginx / HAProxy / AWS ALB — inspects URL/Headers)
         ├── /api/orders ──► [ Order Service Fleet (Stateless) ]
         └── /api/users  ──► [ User Service Fleet  (Stateless) ]
```

| Dimension | **L4 Load Balancer** | **L7 Load Balancer (Nginx, HAProxy, ALB)** |
|-----------|---------------------|-------------------------------------------|
| **Inspects** | `(IP, Port)` only | Full HTTP URL, Method, Headers, Cookies |
| **Speed** | Ultra-fast packet forwarding | Slightly higher CPU (terminates TLS + parses HTTP) |
| **Algorithms** | Round Robin, IP Hash, Least Connections | Content-based routing (`/videos` vs `/auth`), Rate Limiting, Sticky Sessions |

### Pull CDN vs. Push CDN
- **Pull CDN:** CDN pulls asset from Origin on first cache miss (`Cache-Control: max-age=86400`), caches at edge. Zero manual sync; great for most web apps.
- **Push CDN:** You actively upload assets to CDN upfront. Great for rarely changing large media/downloads.

---

## 🎯 Question Progression

1. **Foundation:** Contrast **Vertical vs. Horizontal Scaling** and explain what makes an app server **Stateless**.
2. **Core:** When should you place an **L4** vs **L7 Load Balancer**, and when does **Least Connections** beat **Round Robin**? *(When requests have vastly uneven execution times, e.g., quick metadata vs slow report download!).*
3. **Core:** How much storage is needed for 5 years if 10M tweets/day arrive at 500 bytes each? *($10^7 \times 500 = 5\text{ GB/day} \times 365 \times 5 \approx 9.1\text{ TB}$).*

---

## 🏆 Mastery Criteria

- [ ] Compute RPS and 5-year storage estimates in < 60 seconds.
- [ ] Explain Stateless servers, L4 vs L7 Load Balancers, and Pull vs Push CDN cleanly.

---

## ➡️ Next Step

Move to **[Pattern 02: Consistent Hashing & API Gateway](./Pattern-02-Consistent-Hashing-and-API-Gateway.md)**!

