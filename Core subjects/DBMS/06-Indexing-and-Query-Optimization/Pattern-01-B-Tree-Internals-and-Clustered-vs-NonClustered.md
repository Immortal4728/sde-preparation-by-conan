# Pattern 1: B-Tree Internals & Clustered vs. Non-Clustered Indexes

> Understand what an index actually looks like on disk (B+Tree), why a Secondary Index costs an extra hop, and why indexing every column destroys write performance.

---

## 🔍 Beginner Audit: "Just Index Every Column!" (Why That Fails)

If indexes make `SELECT` $1000\times$ faster, why not index every single column in every table?

- ❌ **Over-Indexing Disaster:** Every `INSERT`, `UPDATE`, or `DELETE` must update **every index** on that table to keep B+Trees balanced and sorted! Plus, indexes consume massive RAM (Buffer Pool) and disk.
- ✅ **Strategic Indexing:** Index columns heavily used in `WHERE`, `JOIN ON`, and `ORDER BY`—with high **selectivity/cardinality** (many distinct values like `email` or `user_id`, not `gender` or `is_active`).

---

## Core Technical Intuition — B+Tree & Clustered vs. Secondary

Core mental model:

> **"An index is a sorted book index backed by a shallow B+Tree. Clustered holds the actual book pages; Non-Clustered holds bookmarks pointing to the Primary Key."**

```text
CLUSTERED INDEX (InnoDB PK: id)
Root -> Branch -> Leaf Pages [ ACTUAL ROW DATA: (id=10, name='Ali', email='a@b.com') ]
                  (Doubly-linked leaves -> fast range scans `WHERE id BETWEEN 10 AND 50`!)

NON-CLUSTERED INDEX (Secondary: email)
Root -> Branch -> Leaf Pages [ email='a@b.com' | PK=10 ]
                                                  │
                  Extra Lookup (Bookmark Hop)! ───▼
                  Search Clustered Index for PK=10 to get `name`!
```

### Key Facts About B+Trees (Why Databases Use B+Tree, Not B-Tree, Hash, or Binary Tree)
1. **Shallow Height:** A B+Tree of branching factor 500 and height **4** can index **$500^3 = 125\text{ Million}$ rows** in just **3–4 disk/page reads**!
2. **B-Tree vs. B+Tree (Classic Interview Question):**
   - **B-Tree:** Stores both keys **and** row pointers/data in *every* internal and leaf node (fewer keys fit per disk page $\rightarrow$ taller tree; range scans require backtracking up/down).
   - **B+Tree:** Internal nodes store **keys only** (higher branching factor = shallower tree!); **all data/pointers live in linked leaf nodes** $\rightarrow$ blazing-fast range scans (`BETWEEN`, `>`, `ORDER BY`) by walking the leaf linked list!
3. **Why Not Hash Index by Default?** Hash indexes only support exact `=` lookups—they **cannot** do `<`, `>`, `BETWEEN`, `LIKE 'abc%'`, or `ORDER BY`!

---

## 🛠️ Standard SQL Templates

### 1. Creating & Dropping Indexes
```sql
-- Standard B-Tree index on a Foreign Key (Postgres does NOT auto-index FKs!)
CREATE INDEX idx_orders_user_id ON orders(user_id);

-- Unique index (enforces uniqueness + speeds up lookup)
CREATE UNIQUE INDEX idx_users_email ON users(email);

-- Partial / Filtered Index (Postgres/SQL Server: only index active/pending rows!)
CREATE INDEX idx_orders_pending ON orders(created_at) WHERE status = 'PENDING';
```

---

## 🔍 Step-by-Step Trace Table (Dry Run)

Comparing lookup cost for `SELECT name FROM users WHERE email = 'z@x.com'` on 10M rows:

| Index Setup | Engine Steps | Disk / Page Cost |
|-------------|-------------|------------------|
| **No index on `email`** | Full Table Scan (`Seq Scan`) reading all 10M rows | $O(N)$ — Seconds |
| **Non-Clustered Index on `email`** | 1. Walk `email` B+Tree (~3 hops) $\rightarrow$ gets `PK = 84920`<br>2. Walk `PK` Clustered B+Tree (~3 hops) $\rightarrow$ gets `name` | $O(\log N)$ — ~1–2 ms |
| **Covering Index `(email, name)`** | 1. Walk `(email, name)` B+Tree (~3 hops) $\rightarrow$ `name` is ALREADY in leaf! | $O(\log N)$, **0 heap hops** — < 0.5 ms |

---

## 💡 Conceptual Depth Progression

```text
Full Table Scan O(N) vs Index Lookup O(log N)
        ↓
Why B+Tree (Range Scans + Shallow Disk Reads) vs Hash Index
        ↓
Clustered vs Non-Clustered (Double Lookup Cost)
        ↓
Selectivity / Cardinality (Why indexing boolean fails)
        ↓
Read Speed vs Write Amplification & Buffer Pool RAM
        ↓
UNLABELED RECOGNITION
```

---

## 🛑 Important Pattern Boundaries

| Question / Scenario | Correct Decision | Why? |
|---------------------|------------------|------|
| **Index on boolean `is_deleted` (50% true, 50% false)** | **Don't use a normal index** (use a **Partial Index** if 1% are active/pending) | Low selectivity: reading 50% via random index hops is *slower* than a sequential table scan! |
| **Primary Key choice: Auto-increment `BIGINT` vs `UUIDv4` (MySQL InnoDB)** | **`BIGINT` / `UUIDv7` (time-ordered)** | Random `UUIDv4` inserts into random B+Tree leaf pages, causing **page splits** and cache misses. |
| **Foreign Keys in PostgreSQL** | **Explicitly `CREATE INDEX` on FK columns** | Unlike MySQL InnoDB, Postgres does NOT auto-create an index on Foreign Key columns! |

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
| 1 | Why do databases use **B+Trees** instead of Binary Search Trees or Hash Tables? | Data Structures | Disk page branching factor + linked leaves for range queries. |
| 2 | What is the difference between a **Clustered** and **Non-Clustered** index? How many Clustered indexes can a table have? | Storage | Physical row order (max 1) vs separate pointer tree (many). |
| 3 | Why does adding indexes slow down `INSERT`, `UPDATE`, and `DELETE`? | Trade-off | Write amplification (must update + rebalance every B+Tree). |

### 2. Core (3 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 4 | Why does the query planner ignore an index on `status = 'ACTIVE'` if 90% of rows are `'ACTIVE'`? | Selectivity | Random I/O via index + table lookup costs more than a sequential scan. |
| 5 | Compare **MySQL InnoDB** vs **PostgreSQL** table storage (Clustered PK vs Heap + TID). | Engine Internals | InnoDB stores rows inside PK B+Tree; Postgres stores rows in Heap and all indexes point to tuple ID `(page, offset)`. |
| 6 | You have a `notifications` table with 50M rows where 99.9% are `is_read = true`. You frequently query unread notifications. Best index? | Partial Index | `CREATE INDEX idx_unread ON notifications(user_id) WHERE is_read = false;`. |

### 3. Advanced (2 Questions)
| # | Problem / Scenario | Focus | Target Skill |
|---|--------------------|-------|--------------|
| 7 | Why do random `UUIDv4` Primary Keys degrade `INSERT` throughput at 50M+ rows in MySQL InnoDB? | B+Tree Physics | Random inserts scatter across pages, causing B+Tree page splits & thrashing Buffer Pool RAM. |
| 8 | What happens to a `SELECT` query if you delete a parent row in `users` when `orders.user_id` has a Foreign Key **without** an index? | Lock / Scan | Deleting 1 user triggers a **Full Table Scan + Table Lock** on `orders` to verify no child rows exist! |

---

## 🕵️ Interview Recognition — Pattern Hidden

| # | Scenario | Difficulty | Objective |
|---|----------|------------|-----------|
| 9 | Your team added 12 separate single-column indexes to `orders` to speed up search. Now checkout (`INSERT INTO orders`) takes 400ms instead of 10ms! Why? | Easy-Medium | Write amplification across 12 B+Trees on every `INSERT`. |
| 10 | Deleting 1 inactive user from `users` froze the entire `orders` table for 4 seconds in PostgreSQL. Why? | Medium-Hard | Missing index on the Foreign Key `orders(user_id)` forced a full scan of `orders` during FK validation! |

<details>
<summary>💡 Reveal Pattern Hints</summary>

- **Scenario 9:** Audit and drop unused/redundant indexes; combine single-column indexes into smart Composite Indexes.
- **Scenario 10:** Always create an index on Foreign Key columns (`orders(user_id)`), because Postgres does not auto-index them!
</details>

---

## 🏆 Mastery Criteria

- [ ] Explain why B+Trees only take 3–4 hops for 100M+ rows and support range scans.
- [ ] Explain Clustered vs. Non-Clustered lookup cost.
- [ ] Know when an index hurts performance (low selectivity, write-heavy tables, unindexed FKs).

---

## ➡️ Next Step

Move to **[Pattern 02: Composite Indexes & Leftmost Prefix](./Pattern-02-Composite-Indexes-and-Leftmost-Prefix.md)** to learn the exact column-ordering rules for multi-column indexes!

