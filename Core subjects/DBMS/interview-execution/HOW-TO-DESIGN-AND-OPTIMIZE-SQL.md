# ⚡ How to Design Schemas & Optimize Slow Queries

> Whenever an interviewer gives you a blank slate schema problem or a slow SQL query, run this exact diagnostic checklist instead of guessing.

---

## Part 1: The 5-Step Schema Design Loop (e.g. "Design Zomato / BookMyShow")

1. **List Core Entities (Nouns):** e.g., `Users`, `Theaters`, `Screens`, `Movies`, `Shows`, `Seats`, `Bookings`.
2. **Map Cardinality & Place Foreign Keys:**
   - **1:N:** FK goes on the `N` side (`Shows.movie_id -> Movies.id`).
   - **M:N:** Create a junction table (`ShowSeats(show_id, seat_id, status, version)`).
   - **1:1:** FK + `UNIQUE`.
3. **Check Normalization (3NF) + Snapshots:**
   - Remove repeating comma lists (1NF) and transitive chains (3NF).
   - **Exception:** Snapshot immutable historical facts (`price_paid`, `shipping_address`) directly on `Orders`/`Bookings`!
4. **Pick Primary Keys & Foreign Key Policies:**
   - Use `BIGINT` / `UUIDv7` Surrogate PKs + `UNIQUE` on natural identifiers (`email`).
   - Use `ON DELETE RESTRICT` + soft delete (`deleted_at`) on financial/audit tables.
5. **Design Indexes & Concurrency Safety:**
   - Index all Foreign Keys + hot `WHERE` filters using **Equality-First, Range/Sort-Last**.
   - Identify hot contended rows (e.g., `ShowSeats`) and protect with `FOR UPDATE` or `@Version`!

---

## Part 2: The 6-Step Slow Query Diagnostic Loop

If an interviewer says *"This `SELECT` takes 8 seconds — fix it"*:

| Step | Check This First | What You Fix |
|------|-----------------|--------------|
| **1. Check `EXPLAIN ANALYZE`** | Is it doing `Seq Scan` / `type = ALL` or `Using filesort`? | Missing or ignored index! |
| **2. Check SARGability** | Is `WHERE` wrapping an indexed column (`YEAR(dt)`, `LOWER(email)`, `LIKE '%x'`, type mismatch)? | Unwrap column (`dt >= ... AND dt < ...`) or add Functional Index. |
| **3. Check Index Column Order** | Does composite index `(a, b)` match the query's `WHERE` + `ORDER BY`? | Put `=` columns first, range/sort columns last! |
| **4. Eliminate Table Heap Hops** | Does the query only need 2 columns (`SELECT status, total`)? | Create a **Covering Index** (`INCLUDE`) for `Index Only Scan`. |
| **5. Fix Pagination & Subqueries** | Using `OFFSET 100000`, correlated subqueries, or `UNION`? | Switch to **Keyset Pagination** (`id > ?`), **CTEs/Window Functions**, and **`UNION ALL`**. |
| **6. Check ORM / App Pattern** | Is the app firing 101 queries in a loop (**N+1 Problem**)? | Fetch in 1 `JOIN` or `WHERE id IN (...)` batch! |

---

## Part 3: Signal-to-SQL-Pattern Quick Map

| Signal in Problem Statement | Reach Immediately For |
|-----------------------------|-----------------------|
| *"Top K per group / department / category"* | `CTE` + `DENSE_RANK() OVER (PARTITION BY ... ORDER BY ... DESC)` |
| *"Most recent / first event per user"* | `ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY ts DESC, id DESC) = 1` |
| *"Compare with yesterday / previous event"* | `LAG()` / `LEAD()` (or Self-Join on `date - 1 day` if missing dates exist!) |
| *"Consecutive N days / IDs streak"* | Gap-and-Islands: `id - ROW_NUMBER() OVER (ORDER BY id)` |
| *"Users who never did X"* | `LEFT JOIN ... WHERE right.id IS NULL` or `NOT EXISTS (...)` *(never `NOT IN`!)* |
| *"Counts for condition A and condition B in 1 row"* | Conditional Aggregation: `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` |
| *"Prevent double-booking / overselling"* | `SELECT ... FOR UPDATE` (high contention) or `UPDATE ... WHERE stock >= qty` / `@Version` |

