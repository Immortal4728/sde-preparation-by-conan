# 📐 Normalization & Schema Design — Patterns & Fundamentals

> Normalization isn't academic trivia — it is how you stop data from silently contradicting itself during updates, inserts, and deletes.

---

## 📖 Essential Vocabulary (Read First!)

| Term | Rule | Example |
|------|------|---------|
| **Functional Dependency ($X \rightarrow Y$)** | Knowing $X$ uniquely determines $Y$ | `user_id -> email` (one `user_id` always maps to one `email`) |
| **Partial Dependency** | Non-key attribute depends on only **part** of a Composite PK | PK is `(order_id, product_id)`, and `product_name` depends only on `product_id` |
| **Transitive Dependency** | Non-key attribute depends on **another non-key attribute** ($A \rightarrow B \rightarrow C$) | `emp_id -> zip_code -> city` |
| **Update Anomaly** | Same fact stored in multiple rows; updating one leaves stale duplicates | Changing a department name in 100 employee rows |
| **Insertion Anomaly** | Cannot insert fact A because unrelated fact B doesn't exist yet | Cannot create a new `Department` until at least 1 `Employee` joins it |
| **Deletion Anomaly** | Deleting row A accidentally erases unrelated fact B | Deleting the last employee in a department wipes out the department's existence |

---

## 🎯 Pattern Roadmap

| Pattern | Focus | Main Question |
|---------|-------|---------------|
| [Pattern 01: Functional Dependencies & 1NF–3NF](./Pattern-01-Functional-Dependencies-and-1NF-2NF-3NF.md) | Atomic values, partial & transitive dependencies, anomaly elimination | *"What redundancy or dependency bug breaks this table under updates?"* |
| [Pattern 02: BCNF & Denormalization Trade-offs](./Pattern-02-BCNF-and-Denormalization-Tradeoffs.md) | Strict BCNF rule, read-heavy performance vs write safety | *"When should I split further (BCNF), and when should I intentionally duplicate data?"* |

