# 🔑 Relational Model & Keys — Patterns & Fundamentals

> Every database bug starts with a weak key or broken relationship. Master keys and cardinality first, and schema design clicks automatically.

---

## 📖 Essential Vocabulary (Read First!)

| Term | Meaning / Rule | Example |
|------|----------------|---------|
| **DBMS vs RDBMS** | **DBMS** stores data as files/hierarchies without relational links; **RDBMS** stores data in tables (relations) with Keys, Constraints & ACID | File/XML store vs PostgreSQL / MySQL |
| **Schema vs Instance** | **Schema** = blueprint/structure (`CREATE TABLE`); **Instance** = actual snapshot of rows at a moment in time | Table definition vs 500 user rows right now |
| **Tuple / Attribute / Domain** | **Tuple** = 1 row; **Attribute** = 1 column; **Domain** = allowed value set for a column | Row `(1, 'Ali')`, column `age`, domain `INT >= 0` |
| **Degree / Cardinality** | **Degree** = number of columns; **Cardinality** = number of rows (or relationship ratio 1:N) | 4 columns (Degree 4), 1000 rows |

### Three-Schema Architecture & Data Independence
```text
1. External Level (View)       ──► What specific users/APIs see (Views, DTO projections)
2. Conceptual Level (Logical)  ──► Full table structure, keys, constraints (`CREATE TABLE`)
3. Internal Level (Physical)   ──► How bytes, B+Trees, and pages sit on disk
```
- **Logical Data Independence:** Changing the Conceptual schema (adding a column/splitting a table) without breaking External Views/apps. *(Harder to achieve)*
- **Physical Data Independence:** Changing the Internal storage (adding an index, moving to SSD, partitioning) without changing SQL queries or Conceptual tables. *(Easy in RDBMS!)*

---

## 🔑 Key Hierarchy Vocabulary

| Term | Rule | Example (`Users` & `Orders`) | Valid or Invalid? |
|------|------|------------------------------|-------------------|
| **Super Key** | Any set of columns that uniquely identifies a row | `{user_id, email}` | ✅ Valid *(has extra columns)* |
| **Candidate Key** | **Minimal** Super Key (no unnecessary columns) | `{user_id}` or `{email}` | ✅ Valid |
| **Primary Key (PK)** | The **one** Candidate Key chosen as the row identifier (unique + `NOT NULL`) | `user_id` | ✅ Valid |
| **Alternate Key** | Candidate Keys **not** chosen as the Primary Key | `email` (`UNIQUE`) | ✅ Valid |
| **Composite Key** | A Primary Key made of **2+ columns** combined | `(order_id, product_id)` | ✅ Valid |
| **Foreign Key (FK)** | Column in Child table referencing PK/Unique Key of Parent table | `Orders.user_id -> Users.user_id` | ✅ Valid |

---

## 🛠️ Standard SQL Quick Reference

```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    email   VARCHAR(255) NOT NULL UNIQUE
);

CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    user_id  BIGINT NOT NULL,
    CONSTRAINT fk_orders_user
        FOREIGN KEY (user_id) REFERENCES users(user_id)
        ON DELETE RESTRICT
);
```

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: Keys & Integrity Constraints](./Pattern-01-Keys-and-Integrity-Constraints.md) | Candidate/Primary/Foreign keys, `NULL` traps, cascade behaviors | *"How do I guarantee every row is unique and no orphan records exist?"* |
| [Pattern 02: Cardinality & ER Modeling](./Pattern-02-Cardinality-and-ER-Modeling.md) | 1:1, 1:N, M:N mapping, junction tables | *"Where does the Foreign Key go, and when do I need a bridge table?"* |

