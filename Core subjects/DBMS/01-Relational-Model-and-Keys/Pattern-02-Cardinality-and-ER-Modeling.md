# Pattern 2: Cardinality & ER Modeling

> Translate real-world entities into clean relational tables by knowing exactly where the Foreign Key belongs and when a relationship requires its own junction table.

---

## 🔍 Beginner Audit: Where Does the Foreign Key Go?

Beginners often guess which table gets the Foreign Key or put comma-separated IDs inside a single column:

- ❌ **Wrong (`Users` table stores `order_ids = "101,105,109"`):** Violates 1NF, breaks Foreign Keys, makes joins and indexing impossible.
- ✅ **Correct (FK always goes on the "Many" side):** Each `Order` belongs to one `User`, so `orders` holds `user_id`.

---

## Core Technical Intuition — The 3 Cardinalities

Core mental model:

> **"For each relationship between A and B, how many Bs can one A have, and how many As can one B have?"**

```text
1. ONE-TO-ONE (1:1)       [Users] 1 ──── 1 [UserProfiles]
   Rule: FK goes on either side (usually the optional/child table) + UNIQUE constraint!

2. ONE-TO-MANY (1:N)      [Users] 1 ──── N [Orders]
   Rule: FK ALWAYS goes on the N (Many) side -> Orders(user_id).

3. MANY-TO-MANY (M:N)     [Students] M ──── N [Courses]
   Rule: Impossible with just 2 tables! Create a JUNCTION TABLE:
         [Students] 1 ── N [Enrollments(student_id, course_id)] N ── 1 [Courses]
```

---

## 🛠️ Standard SQL Templates

### 1. One-to-One (1:1) — Enforcing "At Most One"
```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    username VARCHAR(50) NOT NULL
);

CREATE TABLE user_profiles (
    id      BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL UNIQUE, -- UNIQUE turns 1:N into 1:1!
    bio     TEXT,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### 2. Many-to-Many (M:N) — Junction / Bridge Table
```sql
CREATE TABLE students (id BIGINT PRIMARY KEY, name VARCHAR(100));
CREATE TABLE courses  (id BIGINT PRIMARY KEY, title VARCHAR(100));

CREATE TABLE enrollments (
    student_id  BIGINT NOT NULL,
    course_id   BIGINT NOT NULL,
    enrolled_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES students(id),
    FOREIGN KEY (course_id)  REFERENCES courses(id)
);
```

### 3. Self-Referencing 1:N (Trees / Hierarchies)
```sql
CREATE TABLE employees (
    id         BIGINT PRIMARY KEY,
    name       VARCHAR(100),
    manager_id BIGINT NULL, -- Top CEO has NULL manager_id
    FOREIGN KEY (manager_id) REFERENCES employees(id)
);
```

### 4. ER Building Blocks (Interview Quick Terms)
- **Strong vs. Weak Entity:** Strong has its own PK (`Users(id)`); Weak depends on an owner's PK + partial key (`OrderItems(order_id, item_no)`).
- **Attribute Types:** **Simple** (`age`), **Composite** (`full_name` $\rightarrow$ `first, last`), **Single-valued vs Multivalued** (`phone_numbers` $\rightarrow$ move to child table!), **Derived** (`age` computed from `dob`).

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Tracing why M:N (`Students` & `Courses`) **breaks** without a junction table:

| Attempt | Table Design | Why It Fails |
|---------|-------------|--------------|
| **Attempt 1** | Put `course_id` in `students` | A student can only take **1** course unless you duplicate the whole student row. |
| **Attempt 2** | Put `student_ids = "1,2,5"` in `courses` | Cannot enforce Foreign Key; cannot index; `JOIN` requires slow string parsing. |
| **Attempt 3** | Junction table `enrollments(student_id, course_id)` | ✅ Breaks M:N into two clean 1:N relationships (`students 1:N enrollments` and `courses 1:N enrollments`). |

---

## 💡 Conceptual Depth Progression

```text
Identify Entities & Attributes
        ↓
1:1 (FK + UNIQUE)
        ↓
1:N (FK on the N side)
        ↓
M:N (Junction Table)
        ↓
Self-Referencing 1:N / M:N (Managers, Followers Graph)
        ↓
Weak Entities (Identifying Relationships)
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Relationship Scenario | Correct Design | Common Mistake |
|-----------------------|----------------|----------------|
| **Twitter Follow Graph (`User` follows `User`)** | Self-referencing M:N table `follows(follower_id, followee_id)` | Trying to store follower arrays inside `users`. |
| **1:1 Split (`Users` vs `UserAuth` / `UserProfile`)** | Split large/sensitive columns (`password_hash`, `avatar_blob`) into 1:1 table | Keeping 60 columns in one table, slowing down `SELECT *` scans. |
| **E-Commerce Order & Products** | M:N `order_items(order_id, product_id, unit_price, qty)` | Forgetting to snapshot `unit_price` inside `order_items`! |

---

## 📊 Difficulty Distribution

| Depth Tier | Count |
|------------|-------|
| **Foundation** | 2 |
| **Core** | 3 |
| **Advanced / Design** | 3 |
| **Interview Recognition (Pattern Hidden)** | 2 |
| **Total** | **10** |

---

## 🎯 Question Progression (Curated 10-Question Set)

### 1. Foundation (2 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 1 | Why does a 1:1 relationship need a `UNIQUE` constraint on the Foreign Key? | Modeling | Differentiating 1:1 from 1:N structurally. |
| 2 | Model `Department` and `Employee` where each employee belongs to one department. | 1:N | Placing `dept_id` on `Employee`. |

### 2. Core (3 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 3 | Model `Authors` and `Books` where a book can have multiple authors and an author writes multiple books. | M:N | Designing `book_authors` junction table. |
| 4 | Employees Earning More Than Their Managers | <a href="https://leetcode.com/problems/employees-earning-more-than-their-managers/" target="_blank">LeetCode 181</a> | Querying a self-referencing 1:N hierarchy. |
| 5 | The Number of Employees Which Report to Each Employee | <a href="https://leetcode.com/problems/the-number-of-employees-which-report-to-each-employee/" target="_blank">LeetCode 1731</a> | Aggregating across a self-referencing 1:N table. |

### 3. Advanced / Design (3 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 6 | Model **Instagram** (`Users`, `Posts`, `Likes`, `Follows`) in SQL tables. | Full ER Design | Multiple 1:N and M:N tables with composite PKs on `likes(user_id, post_id)`. |
| 7 | Friend Requests II: Who Has the Most Friends | <a href="https://leetcode.com/problems/friend-requests-ii-who-has-the-most-friends/" target="_blank">LeetCode 602</a> | Reasoning over bidirectional M:N friendship records. |
| 8 | Model **Splitwise** (`Users`, `Expenses`, `ExpenseSplits`) cleanly. | Domain Modeling | Handling payer + multiple split participants via junction table. |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | In an e-commerce DB, `order_items` only links `(order_id, product_id, qty)`. Product prices changed yesterday, and now last year's invoices show the wrong total! Fix the schema. | Medium | Recognize historical snapshot attributes on junction tables (`price_at_purchase`). |
| 10 | You need a `notifications` table that can link to *either* a `post_id`, `comment_id`, or `order_id`. Compare 3 ways to model this polymorphic relationship. | Hard | Evaluate nullable FKs vs separate tables vs `(entity_type, entity_id)`. |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** Store `unit_price_at_purchase` directly inside `order_items` so historical orders remain immutable when `products.price` updates.
- **Scenario 10:** Separate nullable FK columns preserve DB referential integrity; `(entity_type, entity_id)` is flexible but loses native `FOREIGN KEY` enforcement.
</details>

---

## 🏆 Mastery Criteria

- [ ] Place Foreign Keys accurately for 1:1, 1:N, and M:N relationships.
- [ ] Explain why `UNIQUE` on the FK enforces 1:1.
- [ ] Design self-referencing hierarchies and M:N junction tables with extra attributes (like `unit_price_at_purchase`).

---

## ➡️ Next Step

Move to **[Section 02: Normalization & Schema Design](../02-Normalization-and-Schema-Design/README.md)** to eliminate update anomalies and learn when to break rules intentionally!

