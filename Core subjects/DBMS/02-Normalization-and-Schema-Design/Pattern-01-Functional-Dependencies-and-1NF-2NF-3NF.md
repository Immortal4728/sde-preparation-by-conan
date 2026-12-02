# Pattern 1: Functional Dependencies & 1NF, 2NF, 3NF

> Eliminate data redundancy and Insert/Update/Delete anomalies by making every column depend on "the key, the whole key, and nothing but the key."

---

## 🔍 Beginner Audit: Why Not Put Everything in One Mega-Table?

Suppose an e-commerce app stores everything in a single `OrderDetails` table: `(order_id, product_id, product_name, user_id, user_city)`:

- ❌ **Mega-Table Failure:**
  - **Update Anomaly:** User moves from Delhi to Mumbai $\rightarrow$ you must update 500 past order rows. Miss 1 row, and the DB contradicts itself.
  - **Insertion Anomaly:** You add a new product `"Laptop"`, but cannot store it until someone actually buys it!
  - **Deletion Anomaly:** A customer cancels the only order containing `"Laptop"`, and all record of `"Laptop"` vanishes.
- ✅ **Normalized (3NF):** Split into `Users`, `Products`, `Orders`, and `OrderItems`. Every fact lives in **one single source of truth**.

---

## Core Technical Intuition — The 3 Normal Forms

Core mental model:

> **"Does every non-key column describe ONLY the Primary Key — the whole key, and nothing else?"**

```text
UNNORMALIZED TABLE
   │
   ▼  1NF: Atomic cells + Primary Key (No arrays/lists like "Java, SQL")
FIRST NORMAL FORM (1NF)
   │
   ▼  2NF: Remove PARTIAL dependencies (Applies when PK is composite: (A, B))
SECOND NORMAL FORM (2NF)
   │
   ▼  3NF: Remove TRANSITIVE dependencies (No non-key -> non-key chains)
THIRD NORMAL FORM (3NF)
```

### The One-Line Summary
1. **1NF (Atomic):** One value per cell, no repeating groups/columns (`phone1, phone2`).
2. **2NF (Whole Key):** Already 1NF + every non-key column depends on the **entire** Composite PK (if PK is a single column, 1NF automatically satisfies 2NF!).
3. **3NF (Nothing But the Key):** Already 2NF + no non-key column determines another non-key column ($PK \rightarrow A \rightarrow B$ is forbidden).

### Finding Candidate Keys: Attribute Closure ($X^+$) & Canonical Cover
- **Attribute Closure ($X^+$):** Start with $\{X\}$, repeatedly add $Y$ whenever $Z \rightarrow Y$ and $Z \subseteq \text{current set}$. If $X^+$ contains **all columns**, $X$ is a Super Key (and if minimal, a **Candidate Key**!).
- **Canonical Cover ($F_c$):** The minimal equivalent set of Functional Dependencies after stripping extraneous attributes on the LHS/RHS and redundant rules—used to build lossless, dependency-preserving 3NF tables.

---

## 🛠️ Standard SQL Normalization Example

### Before (Violates 1NF, 2NF, 3NF)
```sql
-- ❌ Bad: composite PK (order_id, product_id), plus transitive user_id -> user_city
CREATE TABLE bad_orders (
    order_id     BIGINT,
    product_id   BIGINT,
    product_name VARCHAR(100), -- Violates 2NF (depends only on product_id)
    user_id      BIGINT,       -- Violates 2NF (depends only on order_id)
    user_city    VARCHAR(100), -- Violates 3NF (order_id -> user_id -> user_city)
    tags         VARCHAR(255), -- Violates 1NF ("fast,sale,tech")
    PRIMARY KEY (order_id, product_id)
);
```

### After (Clean 3NF)
```sql
CREATE TABLE users       (user_id BIGINT PRIMARY KEY, user_city VARCHAR(100));
CREATE TABLE products    (product_id BIGINT PRIMARY KEY, product_name VARCHAR(100));
CREATE TABLE orders      (order_id BIGINT PRIMARY KEY, user_id BIGINT REFERENCES users(user_id));
CREATE TABLE order_items (
    order_id   BIGINT REFERENCES orders(order_id),
    product_id BIGINT REFERENCES products(product_id),
    PRIMARY KEY (order_id, product_id)
);
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Testing a table `CourseAssignments(student_id, course_id, student_name, dept_id, dept_name)` with Composite PK `(student_id, course_id)`:

| Column | Depends On | Normal Form Check | Action Needed |
|--------|-----------|-------------------|---------------|
| `student_name` | `student_id` only | ❌ Fails **2NF** (Partial dependency on part of PK) | Move to `Students(student_id, ...)` |
| `dept_id` | `student_id` only | ❌ Fails **2NF** | Move to `Students(student_id, student_name, dept_id)` |
| `dept_name` | `dept_id` (not PK!) | ❌ Fails **3NF** (Transitive: `student_id -> dept_id -> dept_name`) | Move to `Departments(dept_id, dept_name)` |

---

## 💡 Conceptual Depth Progression

```text
Spot Update / Insert / Delete Anomalies
        ↓
Identify Functional Dependencies (X -> Y)
        ↓
Fix Repeating Groups (1NF)
        ↓
Fix Partial Dependencies on Composite PKs (2NF)
        ↓
Fix Transitive Chains A -> B -> C (3NF)
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Question / Trap | Correct Answer | Why? |
|-----------------|----------------|------|
| **Table has single-column PK `id`. Can it violate 2NF?** | **No.** | Partial dependency requires a **composite** PK (2+ columns). It *can* still violate 1NF or 3NF! |
| **Should I store `age` alongside `date_of_birth`?** | **No (store `dob` only).** | `age` is derived data (`dob -> age`), causing stale data as time passes. |
| **Is `total_price = qty * unit_price` a 3NF violation?** | **Yes (derived/transitive).** | Unless snapshotted for invoice auditing, derived columns risk drifting out of sync. |

---

## 📊 Difficulty Distribution

| Depth Tier | Count |
|------------|-------|
| **Foundation** | 3 |
| **Core** | 3 |
| **Advanced** | 2 |
| **Interview Recognition (Pattern Hidden)** | 2 |
| **Total** | **10** |

---

## 🎯 Question Progression (Curated 10-Question Set)

### 1. Foundation (3 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 1 | Give concrete examples of Insert, Update, and Delete anomalies on an unnormalized table. | Theory | Understanding *why* normalization exists. |
| 2 | Why does a table with columns `skill_1, skill_2, skill_3` violate 1NF? | 1NF | Eliminating repeating column groups via a child table. |
| 3 | Given `PK = (emp_id, project_id)` and column `emp_name`, which Normal Form fails? | 2NF | Identifying partial dependency. |

### 2. Core (3 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 4 | Table `Employees(emp_id PK, name, mgr_id, mgr_name)`. Normalize it to 3NF. | 3NF | Removing transitive dependency (`emp_id -> mgr_id -> mgr_name`). |
| 5 | Given relation $R(A, B, C, D)$ with FDs $A \rightarrow B$, $B \rightarrow C$, $A \rightarrow D$. Find Candidate Key and highest Normal Form. | FD Analysis | Key finding ($A^+$ covers all) $\rightarrow$ 2NF (fails 3NF due to $A \rightarrow B \rightarrow C$). |
| 6 | Fix Names in a Table | <a href="https://leetcode.com/problems/fix-names-in-a-table/" target="_blank">LeetCode 1667</a> | Handling unclean non-normalized string values in SQL. |

### 3. Advanced (2 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 7 | Given $R(A, B, C, D)$ with PK $(A, B)$ and FDs $AB \rightarrow C$, $B \rightarrow D$. Decompose cleanly into 3NF. | Lossless Join | Splitting into $R_1(A, B, C)$ and $R_2(B, D)$ preserving dependency & join. |
| 8 | What is a **Lossless Join** vs. **Dependency Preservation** during decomposition? | Theory | Ensuring `JOIN`ing split tables doesn't create phantom rows. |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | A `payments` table has `(payment_id PK, user_id, plan_id, plan_name, plan_price)`. When you raise the Pro plan price from \$10 to \$15, half the dashboard reports show \$10 and half show \$15. Why? | Medium | Spot 3NF transitive violation (`plan_id -> plan_name, plan_price`) vs intentional invoice snapshot. |
| 10 | An app stores user tags in a `VARCHAR` column `"java,spring,sql"`. Users complain searching by `"java"` is slow and `"javascript"` matches `"java"`. What normal form was broken and how do you redesign it? | Medium | Diagnose 1NF violation; move to `user_tags(user_id, tag_id)`. |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** `plan_name` and `plan_price` depend on `plan_id` (3NF violation). Move plan metadata to `plans(id, name, price)` and keep `amount_paid` in `payments` only as an immutable historical snapshot.
- **Scenario 10:** Comma-separated lists break 1NF and prevent B-Tree indexing (`LIKE '%java%'` forces full table scan). Use a normalized M:N `user_tags` table.
</details>

---

## 🏆 Mastery Criteria

- [ ] State 1NF, 2NF, and 3NF clearly without textbook jargon.
- [ ] Find Candidate Keys given a set of Functional Dependencies.
- [ ] Decompose any unnormalized schema into clean 3NF tables without losing data.

---

## ➡️ Next Step

Move to **[Pattern 02: BCNF & Denormalization Trade-offs](./Pattern-02-BCNF-and-Denormalization-Tradeoffs.md)** to learn when 3NF still has edge-case anomalies and when senior engineers intentionally break 3NF for speed!

