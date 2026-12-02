# Pattern 1: Keys & Integrity Constraints

> Guarantee row identity and prevent corrupt, duplicate, or orphaned records at the database engine level rather than trusting application code alone.

---

## 🔍 Beginner Audit: Why Enforce Keys in the Database?

Suppose you rely only on Java/Spring Boot code to check if an `email` already exists before inserting a user:

- ❌ **App-Only Validation (Race Condition):** Two concurrent requests check `SELECT * FROM users WHERE email = 'a@b.com'`, both get empty results, and **both insert**—creating duplicate users!
- ✅ **Database Constraints (`PRIMARY KEY`, `UNIQUE`, `FOREIGN KEY`):** The database engine uses atomic locks/index checks to reject duplicates and invalid references **guaranteed**, even under 1,000 concurrent threads.

---

## Core Technical Intuition — The Key Hierarchy

Core mental model:

> **"What is the minimum set of columns that uniquely identifies a row, and how do tables safely point to one another?"**

```text
ALL SUPER KEYS (e.g., {id}, {email}, {id, name}, {id, email})
       │
       ▼  Strip redundant columns (Minimality)
CANDIDATE KEYS ({id}, {email})
       │
       ├──► Chosen as main identifier ──► PRIMARY KEY ({id})  [Unique + NOT NULL]
       └──► Remaining candidates      ──► ALTERNATE KEY ({email}) [UNIQUE constraint]
```

### Foreign Key Referential Actions (What happens when Parent is deleted?)

| Action | Behavior on `DELETE` / `UPDATE` of Parent | When to Use |
|--------|------------------------------------------|-------------|
| `RESTRICT` / `NO ACTION` | **Blocks** parent deletion if child rows exist | Default & safest for financial/order records |
| `CASCADE` | Automatically **deletes** all child rows | Dependent data (e.g., deleting a Post deletes its Comments) |
| `SET NULL` | Sets child's FK column to `NULL` | Optional link (e.g., deleting a Manager leaves Employee unassigned) |

---

## 🛠️ Standard SQL Templates

### 1. Composite Primary Key (When 1 column isn't enough)
```sql
CREATE TABLE order_items (
    order_id   BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    quantity   INT NOT NULL CHECK (quantity > 0),
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(product_id) ON DELETE RESTRICT
);
```

### 2. Surrogate Key vs. Natural Key
```sql
-- Natural Key: Uses real-world data (dangerous if it ever changes, e.g., email/SSN)
CREATE TABLE users_natural (
    email VARCHAR(255) PRIMARY KEY
);

-- Surrogate Key: Artificial immutable ID (preferred in 95% of backend systems)
CREATE TABLE users_surrogate (
    id    BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE
);
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Tracing `UNIQUE` constraint + `NULL` behavior across SQL engines (`users(id PK, phone UNIQUE)`):

| Operation | `id` | `phone` | Allowed? | Why? |
|-----------|------|---------|----------|------|
| Insert 1 | `1` | `'999'` | ✅ Yes | Both PK and phone are unique |
| Insert 2 | `1` | `'888'` | ❌ Fail | PK violation (`id = 1` exists) |
| Insert 3 | `NULL` | `'777'` | ❌ Fail | PK cannot be `NULL` |
| Insert 4 | `2` | `NULL` | ✅ Yes | `UNIQUE` allows `NULL` |
| Insert 5 | `3` | `NULL` | ✅ Yes (MySQL/Postgres)* | `NULL != NULL` in SQL standard (unknown != unknown) |

*(Note: In SQL Server, a standard `UNIQUE` constraint only allows one `NULL` unless filtered).*

---

## 💡 Conceptual Depth Progression

```text
Super Key vs Candidate Key
        ↓
Primary Key vs Unique Key (NULL rules)
        ↓
Composite Keys
        ↓
Foreign Keys & Referential Integrity
        ↓
CASCADE vs RESTRICT vs SET NULL
        ↓
Surrogate (UUID/BIGINT) vs Natural Keys
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Scenario / Requirement | Correct Choice | Why Not the Alternative? |
|------------------------|----------------|--------------------------|
| **Value can change over time (email, username)** | **Surrogate PK (`id`) + `UNIQUE(email)`** | Updating a Natural PK cascades updates across all Foreign Keys. |
| **Financial `Orders` linked to `Users`** | **`ON DELETE RESTRICT` + soft delete (`deleted_at`)** | `ON DELETE CASCADE` would wipe audit/payment history if a user deletes their account. |
| **Uniqueness across multiple columns together** | **`UNIQUE(col_a, col_b)`** | Individual `UNIQUE` constraints on `col_a` and `col_b` are much stricter than their combination. |

---

## 📊 Difficulty Distribution

| Depth Tier | Count |
|------------|-------|
| **Foundation** | 3 |
| **Core** | 3 |
| **Advanced / Design** | 2 |
| **Interview Recognition (Pattern Hidden)** | 2 |
| **Total** | **10** |

---

## 🎯 Question Progression (Curated 10-Question Set)

### 1. Foundation (3 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 1 | Difference between `PRIMARY KEY` and `UNIQUE` constraint? | Theory | `NOT NULL` rule, count per table, clustered index impact. |
| 2 | Can a table have multiple Candidate Keys? Can it have multiple Primary Keys? | Theory | Candidate vs Primary vs Alternate Key distinction. |
| 3 | Duplicate Emails | <a href="https://leetcode.com/problems/duplicate-emails/" target="_blank">LeetCode 182</a> | Spotting duplicate values when a `UNIQUE` constraint was missing. |

### 2. Core (3 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 4 | Delete Duplicate Emails | <a href="https://leetcode.com/problems/delete-duplicate-emails/" target="_blank">LeetCode 196</a> | Deduplicating rows while keeping the minimum PK `id`. |
| 5 | Employees Whose Manager Left the Company | <a href="https://leetcode.com/problems/employees-whose-manager-left-the-company/" target="_blank">LeetCode 1978</a> | Detecting broken/orphaned references where FK wasn't enforced. |
| 6 | Insert two rows with `NULL` in a `UNIQUE` column — what happens and why? | SQL Standard | Three-valued logic (`NULL != NULL`). |

### 3. Advanced / Design (2 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 7 | Design an `enrollments` table where a student can enroll in a course only once, with grades. | Schema Design | Composite PK `(student_id, course_id)` vs Surrogate `id` + `UNIQUE(student_id, course_id)`. |
| 8 | Why do production backends prefer `BIGINT` / `UUIDv7` over `INT` or `UUIDv4` for PKs? | Scaling & Indexes | 2.14B overflow limit (`INT`) and B-Tree random page splits (`UUIDv4`). |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | Your Spring Boot app checks `existsByEmail()` then calls `save()`, yet duplicate emails keep appearing in prod. Why, and how do you fix it? | Medium | Identify check-then-act race condition under concurrency. |
| 10 | Deleting a single test `user` in prod caused 50,000 `payments` rows to vanish silently. What constraint caused this, and what should have been used? | Medium | Diagnose dangerous `ON DELETE CASCADE` vs `RESTRICT` / soft delete. |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** Application-level checks are not atomic across requests. Add a `UNIQUE` constraint on `email` in the DB and catch `DataIntegrityViolationException` in code.
- **Scenario 10:** `ON DELETE CASCADE` on `payments(user_id)`. Financial tables must use `ON DELETE RESTRICT` and soft deletes (`is_deleted` / `deleted_at`).
</details>

---

## 🏆 Mastery Criteria

- [ ] Distinguish Super Key, Candidate Key, Primary Key, Alternate Key, and Foreign Key with examples.
- [ ] Explain why `UNIQUE` allows `NULL`s and why `PRIMARY KEY` cannot.
- [ ] Choose wisely between `RESTRICT`, `CASCADE`, and `SET NULL`.
- [ ] Explain Surrogate vs. Natural keys and why DB constraints beat app-only checks.

---

## ➡️ Next Step

Move to **[Pattern 02: Cardinality & ER Modeling](./Pattern-02-Cardinality-and-ER-Modeling.md)** to master 1:1, 1:N, and M:N table relationships!

