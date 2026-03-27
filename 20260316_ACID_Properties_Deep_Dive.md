type: Atomic_Note
tags: [databases, transactions, acid, system-design]
links: ["[[20260316_Databases_and_NoSQL]]", "[[20260316_Multi_Version_Concurrency_Control]]", "[[Index_Database_Internals]]"]

# ACID Properties in Deep Detail

> Context: What do the ACID properties actually mean under the hood of a relational database?

From the perspective of **Martin Kleppmann** (author of *Designing Data-Intensive Applications*), the acronym ACID is often loosely defined and heavily abused by database marketing departments. To truly understand transactional guarantees, we have to look at what each letter physically enforces on disk and in memory.

ACID stands for **Atomicity, Consistency, Isolation, and Durability**. Here is the mechanical truth behind each one.

## 1. Atomicity (Abortability)
In concurrent programming, "atomic" usually means a thread cannot be interrupted mid-operation. **In ACID, Atomicity has nothing to do with concurrency.** (That is Isolation). 

In databases, Atomicity strictly means **Abortability**. It guarantees that a transaction is treated as a single, indivisible unit of work. 
- If a transaction consists of 5 `UPDATE` statements, and the 4th one fails (due to a constraint violation, or the server crashing), the database guarantees it will *abort* the transaction and safely discard/undo the first 3 updates. 
- **Without Atomicity:** If a bank crashes halfway through transferring $100, the money leaves Account A but never arrives in Account B. Atomicity ensures the database state is safely rolled back to exactly how it was before the transaction started. All or nothing.

## 2. Consistency (The Odd One Out)
Kleppmann famously argues that **the "C" doesn't actually belong in ACID.** Atomicity, Isolation, and Durability are properties of the *database*. Consistency is a property of the *application*.

Consistency means that the data must transition from one valid state to another valid state, maintaining all invariants. 
- For example, if your accounting system requires that "Credits = Debits", the database cannot inherently understand or enforce that business logic. The application code must ensure the math is correct.
- The database's only role in Consistency is enforcing structural rules you defined (like Foreign Keys, `UNIQUE` constraints, or `NOT NULL`). If your app tries to write data that violates these rules, the database uses its *Atomicity* to abort the transaction, thereby protecting the *Consistency* of the data model.

## 3. Isolation (Concurrency Control)
Isolation is the hardest part of ACID to implement. It dictates how the database behaves when multiple clients try to read and write to the exact same rows at the exact same time.

If two transactions execute concurrently, Isolation guarantees they will not step on each other's toes.
- **The Theoretical Ideal (Serializability):** The database guarantees that even though transactions execute in parallel, the final result is identical to as if they had executed sequentially, one after another. 
- **The Pragmatic Reality:** True Serializability is catastrophically slow. It requires massive locks that destroy performance. Therefore, modern databases (like PostgreSQL and Oracle) use weaker isolation levels (like *Read Committed* or *Snapshot Isolation*) powered by **MVCC (Multi-Version Concurrency Control)**. MVCC allows readers to read old versions of data while writers write new versions, avoiding locks at the cost of potential race conditions that the application must handle.

## 4. Durability (Safe to Disk)
Durability is the promise that once a transaction successfully commits, its data will not be lost, even if there is a hardware fault, a kernel panic, or someone trips over the server's power cord.

**How is it mechanically achieved?**
Writing directly to the main database tables on a spinning hard drive is very slow because the data is scattered randomly across the disk. If a database had to wait for the hard drive heads to seek and write every row before returning "Success", the database would crawl to a halt.

Instead, databases achieve Durability using a **Write-Ahead Log (WAL)**. 
1. When you commit, the database appends a tiny, sequential text log of your changes to the WAL.
2. Writing sequentially to a disk is incredibly fast. 
3. The database forces the OS to physically sync (`fsync`) that tiny log to the physical disk.
4. It returns "Success" to the user.
5. In the background (asynchronously), the database takes its time updating the actual heavy data tables. 
6. If the power fails, upon reboot, the database simply reads the WAL and replays any changes that didn't make it to the main tables.