type: Atomic_Note
tags: [databases, concurrency, transactions, postgresql]
links: ["[[20260316_Databases_and_NoSQL]]", "[[Index_Database_Internals]]"]

# Multi-Version Concurrency Control (MVCC)

> Context: What is MVCC, and how does it allow databases to handle thousands of concurrent transactions without locking up?

From the perspective of database engineers (particularly those architecting PostgreSQL and Oracle), concurrency is the hardest problem in database design. If User A is reading a table while User B is writing to it, how do you prevent User A from seeing half-written, corrupted data?

The naive solution is **Locking**: If User B is writing, lock the table. User A must wait. But locks destroy performance. 

The modern solution is **Multi-Version Concurrency Control (MVCC)**.

## The Core Principle of MVCC
MVCC operates on a beautifully simple rule: **Readers never block writers, and writers never block readers.**

Instead of overwriting data in place (which requires locking), an MVCC database treats data as immutable. When a row is updated, the database creates an entirely **new version** of that row and leaves the old version intact.

## How it Works (The PostgreSQL Example)
Every transaction in PostgreSQL is given a unique, incrementing Transaction ID (XID). 
Every row on disk has two hidden columns:
- `xmin`: The XID of the transaction that *created* this version of the row.
- `xmax`: The XID of the transaction that *deleted* (or updated) this version of the row.

### 1. Inserting a Row
Transaction 100 inserts `(ID: 1, Name: Alice)`.
- The row is saved with `xmin = 100` and `xmax = 0` (0 means it hasn't been deleted).

### 2. Updating a Row
Transaction 105 wants to change "Alice" to "Alicia".
Instead of overwriting the memory, it:
- Marks the old row with `xmax = 105` (meaning it was deleted by TX 105).
- Inserts a *new* row `(ID: 1, Name: Alicia)` with `xmin = 105` and `xmax = 0`.

### 3. Concurrent Reading (The Magic)
Transaction 102 (a long-running report) started *before* the update and is currently scanning the table.
When it reaches the row, which version does it see?
- It looks at the old row: `xmin = 100` (created before me, so it's visible) and `xmax = 105` (deleted *after* me, so I ignore the deletion). **It sees "Alice".**
- It looks at the new row: `xmin = 105` (created *after* me). **It ignores it.**

Meanwhile, Transaction 108 (started *after* the update) scans the table:
- It looks at the old row: `xmax = 105` (deleted before me). **It ignores it.**
- It looks at the new row: `xmin = 105` (created before me). **It sees "Alicia".**

Both transactions read the exact same disk blocks at the exact same time, but they see completely different, mathematically consistent "snapshots" of the database. Neither had to wait for a lock.

## The Cost of MVCC: Dead Tuples and Vacuuming
Because MVCC never overwrites data, old versions of rows (called "dead tuples") accumulate on disk. If left unchecked, the database will swell in size and performance will degrade because the engine has to scan past millions of invisible rows.

To fix this, MVCC databases require a garbage collection process.
- In PostgreSQL, this is called **VACUUM**. The Autovacuum daemon runs in the background, finds dead tuples that are so old no active transaction could possibly need them anymore, and marks their disk space as available for new data.
- In Oracle/MySQL, they use "Undo Logs" to rebuild old versions dynamically, rather than storing them directly in the main table data. 

*(This is why, in PostgreSQL, doing massive `UPDATE` operations can temporarily bloat your database size until Autovacuum catches up).*