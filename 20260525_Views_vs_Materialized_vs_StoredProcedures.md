type: Atomic_Note
tags: [databases, sql, views, materialized-views, stored-procedures, interview-prep]
links: ["[[20260316_Domain_Logic_in_Stored_Procedures]]", "[[20260316_SQL_Interview_Core_Concepts]]", "[[Index_Databases]]"]

# Views vs Materialized Views vs Stored Procedures

> Context: What is the mechanical difference between a view, a materialized view, and a stored procedure, and when do you use each?

From the perspective of **Joe Celko** (author of *SQL for Smarties*) and **C.J. Date** (who defined the relational model), views, materialized views, and stored procedures all live inside the database — but they are fundamentally different categories of object. The single biggest mistake developers make is treating them as interchangeable. They solve different problems, are stored differently, and have radically different performance profiles.

**The headline**: A view is a saved query (virtual table). A materialized view is a cached query result (physical table). A stored procedure is saved imperative code (programmable logic). They sit on a spectrum from "pure abstraction" to "pure computation."

---

## 1. The Three-Minute Distinction

| | View | Materialized View | Stored Procedure |
|---|---|---|---|
| **What it is** | A saved SELECT query | A saved query result stored as a physical table | Saved imperative code (SQL + procedural logic) |
| **Stores data?** | No — virtual, runs the query every time | Yes — data is physically stored on disk | No — just stores the code |
| **When does it execute?** | Every time you SELECT from it | On a schedule or when manually refreshed | When you CALL/EXECUTE it |
| **Can it modify data?** | No (some have INSTEAD OF triggers, but rare) | No — refresh replaces the data | Yes — INSERT, UPDATE, DELETE, DDL, anything |
| **Can it accept parameters?** | No | No | Yes |
| **Performance** | Slow — runs the underlying query each access | Fast — precomputed data sits on disk | Depends on what it does |
| **Freshness** | Always up-to-date (runs against live data) | Stale until refreshed | N/A (runs fresh each call) |
| **Storage cost** | Zero (just stores the SQL text) | High — duplicates data on disk | Zero (just stores the code) |

---

## 2. Views — The Saved Query (Virtual Table)

A view is a named SELECT statement stored in the database schema. When you query a view, the database rewrites your query to include the view's underlying SELECT.

### What it looks like:

```sql
-- Define the view
CREATE VIEW active_users AS
SELECT u.id, u.name, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.deleted_at IS NULL
GROUP BY u.id, u.name;

-- Query the view — exactly like a table
SELECT * FROM active_users WHERE order_count > 5;
```

### What the database actually executes:

The database expands the view inline:
```sql
SELECT * FROM (
    SELECT u.id, u.name, COUNT(o.id) as order_count
    FROM users u
    LEFT JOIN orders o ON u.id = o.user_id
    WHERE u.deleted_at IS NULL
    GROUP BY u.id, u.name
) AS active_users
WHERE order_count > 5;
```

### When to use views:

| Use case | Why |
|----------|-----|
| **Simplify complex queries** | Hide 6-table joins behind a single name so junior devs don't have to write them |
| **Security / row-level access** | Create a view that omits sensitive columns (e.g., `user_public` without `password_hash`) and grant SELECT on the view, not the table |
| **Backward compatibility** | When you rename/restructure a table, create a view with the old name and same columns so legacy code doesn't break |

### Mechanical truth:

**Views have zero performance benefit.** They do not cache anything. Querying a view with a WHERE clause predicates on the outer query. The database optimizer must push that predicate down into the view's SELECT for the query to be efficient. If it fails to do so (e.g., the view uses `GROUP BY` or window functions), the view computes *every row* before filtering — a massive performance trap.

### Interview trap:

**"Are views faster than tables?"** No. A view is just a macro. The query plan for `SELECT * FROM my_view WHERE id = 5` is identical to `SELECT * FROM (SELECT ...) WHERE id = 5`. The database compiles them the same way.

---

## 3. Materialized Views — The Precomputed Table (Cached Query)

A materialized view is a view whose result set is physically stored on disk as a table. Querying it is as fast as querying a table — because it *is* a table. The cost is that the data is stale until you refresh it.

### What it looks like:

```sql
-- PostgreSQL syntax
CREATE MATERIALIZED VIEW daily_sales_summary AS
SELECT
    date_trunc('day', order_date) as day,
    product_id,
    SUM(quantity) as units_sold,
    SUM(revenue) as total_revenue
FROM orders
GROUP BY date_trunc('day', order_date), product_id;

-- Refresh the data (can be scheduled via cron/pg_cron)
REFRESH MATERIALIZED VIEW daily_sales_summary;
```

### When to use materialized views:

| Use case | Why |
|----------|-----|
| **Expensive aggregations** | A query that scans 50M rows to compute daily sums — run it once, store the result, query it 10,000 times |
| **Data warehouse / OLAP** | Star schemas with enormous fact tables pre-aggregated into smaller, queryable dimensions |
| **Dashboard data** | Dashboards that display the same numbers to thousands of users — compute once, serve many |
| **Read replicas can't help** | When the DB is CPU-bound on complex aggregations, not IO-bound — read replicas share the CPU load but don't reduce the total work |

### Key trade-off: Freshness vs Speed

| Refresh strategy | Staleness | Performance impact |
|-----------------|-----------|-------------------|
| **On-demand** (manual REFRESH) | Stale until someone runs REFRESH | No overhead, but you must remember to refresh |
| **Scheduled** (every N minutes) | Up to N minutes stale | REFRESH is heavy — it scans the entire source |
| **Concurrent refresh** (PostgreSQL) | Near-zero downtime during refresh | Requires a unique index, uses more disk during refresh |

### Materialized View != Index

A materialized view is *not* an index. An index speeds up access to existing rows. A materialized view creates entirely new rows (aggregated, filtered, joined). An index stores a sorted copy of a column. A materialized view stores the result of a full query.

---

## 4. Stored Procedures — Imperative Code in the Database

A stored procedure is a saved program that can contain SQL statements, variables, loops, conditionals, error handling, and transaction control. Unlike views (which are declarative SELECT statements), stored procedures are imperative — they describe *how* to do something, step by step.

### What it looks like:

```sql
-- PostgreSQL PL/pgSQL
CREATE OR REPLACE PROCEDURE transfer_funds(
    from_account_id INT,
    to_account_id INT,
    amount DECIMAL
)
LANGUAGE plpgsql
AS $$
BEGIN
    -- Start an explicit transaction
    SAVEPOINT before_transfer;

    UPDATE accounts SET balance = balance - amount
    WHERE id = from_account_id AND balance >= amount;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Insufficient funds';
    END IF;

    UPDATE accounts SET balance = balance + amount
    WHERE id = to_account_id;

    COMMIT;
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK TO SAVEPOINT before_transfer;
        RAISE;
END;
$$;
```

### When to use stored procedures:

| Use case | Why |
|----------|-----|
| **Complex transactional logic** | Multi-step operations that must succeed or fail atomically (funds transfer, order fulfillment) |
| **Batch processing / ETL** | Read 5M records, transform, write 500K — doing this in Python means 5M rows across the network |
| **Cross-application consistency** | When multiple apps (C# desktop, Java web, Excel VBA) must execute the same logic |
| **Fine-grained security** | Revoke all table permissions, grant EXECUTE on specific procedures |

### What stored procedures can do that views cannot:

| Operation | View | Stored Procedure |
|-----------|------|-----------------|
| Multiple SQL statements | No — one SELECT only | Yes — any number |
| Conditional logic (IF/ELSE) | No | Yes |
| Loops | No | Yes |
| Transaction control (BEGIN/COMMIT/ROLLBACK) | No | Yes |
| Parameters | No | Yes |
| INSERT/UPDATE/DELETE | Only via INSTEAD OF triggers | Native |
| DDL (CREATE TABLE, etc.) | No | Yes |
| Return multiple result sets | No | Yes |

---

## 5. Side-by-Side: Same Problem, Three Approaches

**Problem**: Show daily order totals for the last 7 days.

### View approach (fastest to create, slowest to query):
```sql
CREATE VIEW weekly_orders AS
SELECT date_trunc('day', created_at) as day, COUNT(*) as orders
FROM orders
WHERE created_at >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY date_trunc('day', created_at);
-- Each query scans the orders table — 7M rows every time
```

### Materialized view approach (fastest to query, needs refresh):
```sql
CREATE MATERIALIZED VIEW mv_weekly_orders AS
SELECT date_trunc('day', created_at) as day, COUNT(*) as orders
FROM orders
GROUP BY date_trunc('day', created_at);

-- Query is O(7 rows) instead of O(7M rows)
-- But data is up to N minutes stale
```

### Stored procedure approach (most flexible, most code):
```sql
CREATE PROCEDURE get_weekly_orders(OUT ref refcursor)
LANGUAGE plpgsql AS $$
BEGIN
    -- Can add logging, parameter validation, conditional logic
    -- before running the query
    OPEN ref FOR
    SELECT date_trunc('day', created_at) as day, COUNT(*) as orders
    FROM orders
    WHERE created_at >= CURRENT_DATE - INTERVAL '7 days'
    GROUP BY date_trunc('day', created_at)
    ORDER BY day DESC;
END;
$$;
```

---

## 6. Decision Matrix

| Your requirement | Use this | Why |
|-----------------|----------|-----|
| "I want to simplify a complex query so others can reuse it" | **View** | Zero maintenance, always fresh, no storage cost |
| "I want query speed on an expensive aggregation" | **Materialized View** | Precomputed on disk, reads are O(1) table scan |
| "I need to execute multi-step business logic inside the DB" | **Stored Procedure** | Supports transactions, loops, conditionals, parameters |
| "I want to hide columns from certain users" | **View** | Grant SELECT on the view, not the table |
| "I need real-time data, always fresh" | **View** (or direct query) | Materialized views are always stale |
| "I need to loop through rows and process each one" | **Stored Procedure** | Views cannot iterate |
| "I want a dashboard to load instantly" | **Materialized View** | Precomputed numbers, no query time at all |

---

## 7. The One-Sentence Takeaway

*"A view is a saved query that runs every time (fresh but slow). A materialized view is a saved query result stored as a table (fast but stale until refreshed). A stored procedure is saved imperative code that can do anything SQL can do, one step at a time — they are not alternatives to each other; they serve completely different purposes."*
