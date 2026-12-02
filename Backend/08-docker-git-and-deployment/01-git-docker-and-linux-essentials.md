# 01 — Git, Docker & Linux Essentials

---

## 1. Git Survival Rules

- **`merge` vs. `rebase`:** `merge` preserves full branch history with a merge commit; `rebase` replays your feature commits cleanly onto `main` (linear history—**never rebase shared public branches**!).
- **`reset` vs. `revert`:**
  - `git reset --soft / --hard <commit>`: Rewrites local unpushed history!
  - **`git revert <commit>`:** Creates a **new inverse commit** undoing a bug safely on shared `main` without rewriting history!
- **`git stash` / `git cherry-pick`:** Temporarily shelve uncommitted work (`stash`), or copy one specific commit to another branch (`cherry-pick`).

---

## 2. Docker & `docker-compose` for Java Backends

```dockerfile
# Multi-stage Dockerfile (Keeps final image small & excludes Maven/JDK build cache!)
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn clean package -DskipTests

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```
- Use **`docker-compose.yml`** locally to spin up `postgres` + `redis` + `kafka` + your app with 1 command (`docker compose up -d`).

---

## 3. Essential Linux Debugging Commands

- `lsof -i :8080` / `ss -tulnp` — Find what process is blocking port `8080`.
- `tail -f app.log | grep -i ERROR` — Stream live error logs.
- `ps aux | grep java` / `top` / `htop` / `df -h` — Inspect running processes, CPU/RAM, and disk space.
- `curl -i -X POST http://localhost:8080/api/...` — Test endpoints and inspect HTTP headers directly.

---

## 🏆 Mastery Criteria

- [ ] Explain `merge` vs `rebase` and `reset` vs `revert`.
- [ ] Write a multi-stage Spring Boot `Dockerfile` and spin up Postgres + Redis via `docker-compose`.

