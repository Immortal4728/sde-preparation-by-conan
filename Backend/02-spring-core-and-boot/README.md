# 🌱 Module 02: Spring Core & Spring Boot Internals

> Spring is fundamentally two mechanisms: an **IoC Container** managing object creation/wiring, and **AOP Dynamic Proxies** wrapping cross-cutting behavior (`@Transactional`, `@Async`, `@Cacheable`) around your Beans.

---

## 🗺️ Module Structure

| Document | Focus | Key Question |
|---|---|---|
| [01 — IoC, Dependency Injection & Bean Lifecycle](./01-ioc-di-and-bean-lifecycle.md) | `ApplicationContext`, Constructor vs Field DI, `@Component`/`@Bean`, Scopes, Lifecycle, Circular Deps | *"Why does Spring recommend Constructor Injection over `@Autowired` on fields?"* |
| [02 — Boot Auto-Config & Spring AOP Proxies](./02-spring-boot-autoconfig-and-aop.md) | `@SpringBootApplication`, `@Conditional*`, Profiles, **AOP Proxies & Self-Invocation Trap** | *"Why does calling a `@Transactional` or `@Async` method from inside `this` silently do NOTHING?"* |

