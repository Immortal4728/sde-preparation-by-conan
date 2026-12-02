# 01 — Maven Builds, Dependencies & Fat JARs

> Maven automates **compiling, dependency resolution, testing, and packaging** via `pom.xml`—so your app builds identically on your laptop, CI/CD, and production.

---

## 1. The Maven Lifecycle (`mvn ...`)

Running a later phase automatically runs all earlier phases in order:
`validate` $\rightarrow$ **`compile`** $\rightarrow$ **`test`** $\rightarrow$ **`package`** (builds `.jar`) $\rightarrow$ **`install`** (caches in `~/.m2`) $\rightarrow$ `deploy`.
*(Always run `mvn clean package` to wipe stale `target/` artifacts before packaging!)*

---

## 2. Dependency Scopes & Transitive Conflicts

- **Scopes:** `compile` (default, packaged in JAR), `provided` (needed at compile time, container provides at runtime), `runtime` (e.g., JDBC driver), `test` (JUnit/Mockito—excluded from prod JAR!).
- **Transitive Dependency Conflict:** If Library A pulls `jackson 2.14` and Library B pulls `jackson 2.17`, Maven resolves using **Nearest Definition** in the dependency tree! Fix broken mismatches with `<exclusions>` or Spring Boot's **BOM (`spring-boot-starter-parent`)** which pins compatible versions!

---

## 3. Standard JAR vs. Spring Boot Fat (Uber) JAR

- **Standard JAR:** Contains *only* your `.class` files (missing third-party dependencies!).
- **Spring Boot Fat JAR (`BOOT-INF/lib/`):** Bundles your code **plus** all dependency `.jar`s **plus** Embedded Tomcat inside a single self-contained executable `app.jar` (`java -jar app.jar`)!

---

## 🏆 Mastery Criteria

- [ ] Contrast `compile`, `runtime`, `provided`, and `test` dependency scopes.
- [ ] Debug a conflicting transitive dependency using `mvn dependency:tree` and `<exclusions>`.
- [ ] Explain why a Spring Boot Fat JAR runs standalone without installing Tomcat separately.

---

**Next:** [02 — Servlets, Tomcat & Request Lifecycle](./02-servlets-tomcat-and-request-lifecycle.md)

