# 02 — Servlets, Embedded Tomcat & Request Lifecycle

> Every Spring Boot HTTP API runs on top of the **Servlet API** and an **Embedded Tomcat** server. Knowing this pipeline makes debugging 401s, 404s, slow endpoints, and CORS trivial.

---

## 1. End-to-End Spring MVC Request Flow

```text
HTTP Request ──► [ Tomcat Worker Thread (max ~200 default) ]
                       │
                       ▼
                 [ Servlet Filters ] (Spring Security, CORS, Logging)
                       │
                       ▼
                 [ DispatcherServlet ] (Front Controller!)
                       │
         ┌─────────────┴─────────────┐
         ▼                           ▼
  HandlerMapping              HandlerInterceptor (preHandle -> Controller -> postHandle)
         │                           │
         └─────────────► [ @RestController Method ] ──(Jackson JSON)──► HTTP Response
```

---

## 2. Key Mechanics & SDE-1 Traps

- **Tomcat Thread-Per-Request Pool:** Default `server.tomcat.threads.max = 200`. If an endpoint blocks synchronously on a slow 5-second external API under 200 concurrent requests, **ALL 200 threads block** and the entire server stops accepting even `/health` checks!
- **Servlet Filter vs. Spring `HandlerInterceptor`:**
  - **Filter (Servlet level):** Runs **before** `DispatcherServlet` (wraps raw `HttpServletRequest`/`Response` — Spring Security lives here!).
  - **Interceptor (Spring MVC level):** Runs inside `DispatcherServlet` right before/after Controller methods (has access to the target Controller `HandlerMethod`!).
- **Jackson (`HttpMessageConverter`):** Converts incoming JSON $\rightarrow$ Java DTO (`@RequestBody`) and returned Java DTO $\rightarrow$ JSON automatically using getters/constructors.

---

## 🏆 Mastery Criteria

- [ ] Trace an HTTP request through Tomcat $\rightarrow$ Filters $\rightarrow$ `DispatcherServlet` $\rightarrow$ Interceptor $\rightarrow$ Controller $\rightarrow$ Jackson.
- [ ] Explain why blocking 200 Tomcat threads on slow downstream I/O freezes unrelated endpoints.

---

**Next:** [Module 02 — Spring Core & Boot Internals](../02-spring-core-and-boot/README.md)

