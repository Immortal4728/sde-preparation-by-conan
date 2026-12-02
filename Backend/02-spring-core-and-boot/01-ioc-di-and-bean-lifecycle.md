# 01 — IoC, Dependency Injection & Bean Lifecycle

---

## 1. IoC Container & Dependency Injection (DI)

- **Inversion of Control (IoC):** Instead of `OrderService` doing `new PaymentGateway()`, the **Spring `ApplicationContext`** instantiates Beans, wires dependencies, and injects them!
- **Constructor Injection vs. Field Injection (`@Autowired` on fields):**
  - ✅ **Constructor Injection (Always Prefer!):** Allows `private final` immutable fields, guarantees required dependencies aren't `null`, enables pure JUnit tests (`new OrderService(mockRepo)` without booting Spring!), and **immediately surfaces Circular Dependencies at startup**. *(Note: `@Autowired` is optional when a class has 1 constructor!).*
  - ❌ **Field Injection (`@Autowired private Repo repo;`):** Hides dependencies, breaks `final`, forces reflection in unit tests.

---

## 2. Stereotypes, `@Bean` & Bean Scopes

- **Component Scanning:** `@Component` (generic) $\rightarrow$ `@Service` (business logic), `@Repository` (data layer + translates SQL exceptions into Spring's `DataAccessException`), `@RestController`.
- **`@Configuration` + `@Bean`:** Used to register third-party objects you don't own (e.g., `ObjectMapper`, `PasswordEncoder`, `RestClient`).
- **Scopes:**
  - **`singleton`** *(Default!)*: **1 shared Bean instance per Spring Container** — **MUST be stateless!** Storing mutable user state in a singleton field causes race conditions across requests!
  - **`prototype`:** New instance created every time it is requested/injected.

---

## 3. Bean Lifecycle & Circular Dependencies

`Instantiate -> Populate Properties (DI) -> @PostConstruct -> Ready to Serve -> @PreDestroy`

- **Circular Dependency (`A -> B -> A`):** With Constructor Injection, Spring Boot 2.6+ **fails fast at startup** (good—fix the design by extracting a 3rd shared service `C` or using events!).

---

## 🏆 Mastery Criteria

- [ ] Give 3 reasons why Constructor Injection beats Field Injection.
- [ ] Explain why Spring `singleton` Beans must never hold mutable per-request state.
- [ ] Trace `@PostConstruct` and `@PreDestroy` in the Bean lifecycle.

---

**Next:** [02 — Boot Auto-Config & Spring AOP Proxies](./02-spring-boot-autoconfig-and-aop.md)

