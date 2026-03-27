type: Atomic_Note
tags: [databases, sharding, partitioning, distributed-systems, system-design]
links: ["[[20260316_Databases_and_NoSQL]]", "[[20260316_SQL_vs_NoSQL_ACID_vs_BASE]]", "[[Index_Database_Internals]]"]

# Database Sharding vs Partitioning

> Context: How does Sharding differ from just splitting a database into multiple parts based on some criteria?

From the perspective of **Martin Kleppmann** (author of *Designing Data-Intensive Applications*), the distinction between "sharding" and "splitting" lies entirely in the **hardware architecture**. 

"Splitting the database into multiple parts based on something" is generally called **Partitioning**. 

**Sharding** is just a highly specific, distributed implementation of Partitioning. All Sharding is Partitioning, but not all Partitioning is Sharding. 

Here is exactly how the taxonomy breaks down.

## 1. Vertical Partitioning (Splitting by Columns)
You have a massive `Users` table with 50 columns. It includes basic auth data (email, password_hash) and massive blob data (profile_picture_bytes, bio_text). Every time someone logs in, the database has to scan past megabytes of profile picture data just to read the password hash.

**The Fix:** You split the table vertically. 
- Table 1: `UserAuth` (ID, email, password_hash).
- Table 2: `UserProfile` (ID, bio, profile_picture).
*This is Partitioning. It usually happens on the exact same physical database server.*

## 2. Horizontal Partitioning (Splitting by Rows)
You have a `Purchases` table with 10 billion rows spanning from 2010 to 2026. Querying it is incredibly slow.

**The Fix:** You split the table horizontally based on a "Partition Key" (e.g., the `purchase_date`).
- Table A handles 2010–2015.
- Table B handles 2016–2020.
- Table C handles 2021–2026.
*This is still just Partitioning.* PostgreSQL and MySQL support this natively. The tables still live on the **exact same physical server**, sharing the exact same CPU and RAM. It just makes B-Tree indexes smaller and faster to traverse.

## 3. Sharding (Horizontal Partitioning Across Multiple Servers)
If your `Purchases` table is so massive that the physical hard drive is full, and the CPU is at 100% just trying to keep up with the read/write load, Horizontal Partitioning on a single server will not save you.

You must move the partitions to entirely different physical machines. **This is Sharding.**

- Server 1 (Shard A) holds Users with IDs 1 to 10,000,000.
- Server 2 (Shard B) holds Users with IDs 10,000,001 to 20,000,000.
- Server 3 (Shard C) holds Users with IDs 20,000,001 to 30,000,000.

### The Mechanics of Sharding (The Shard Key)
When the backend application wants to find User 15,000,000, it cannot just run a SQL query against "the database" because there is no single database anymore. 
The application code (or a smart proxy like Vitess) must run a routing algorithm.
1. Inspect the request for the **Shard Key** (e.g., User ID).
2. Calculate the routing: `Which server owns ID 15,000,000? -> Server 2`.
3. Open a TCP connection specifically to Server 2 and execute the query.

### The Nightmare of Sharding
While Sharding gives you infinite horizontal scale (just add more servers), it introduces devastating complexity:
1. **Distributed Joins:** If you want to join a User on Server 1 with an Order on Server 3, you cannot use a SQL `JOIN`. The application must fetch the user from Server 1 into memory, fetch the order from Server 3 into memory, and manually merge them in the Python/Java code.
2. **The "Hot Key" Problem (Celebrity Problem):** If you shard a social network alphabetically by username, the shard holding the letter "T" might run perfectly fine. But if Taylor Swift posts a photo, millions of requests instantly hit the "T" shard, melting that specific server while the rest of the cluster sits idle. (This is why engineers usually use *Consistent Hashing* rather than alphabetical or range-based shard keys).