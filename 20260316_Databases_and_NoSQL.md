type: Atomic_Note
tags: [databases, nosql, data-storage, distributed-systems]
links: ["[[20260316_Software_Engineering_Knowledge_Map]]", "[[Index_Databases]]"]

# Databases & NoSQL

> Context: High-density answers for relational, non-relational storage, and schema management.

## Databases

**DB Migrations (MySQL to PostgreSQL):** Key issues: varying dialect syntaxes (`AUTO_INCREMENT` vs `SERIAL`), type differences (JSONB vs JSON, Boolean mapping), and index formats. You need dual writes, a bulk data transfer phase (pgloader), and an atomic switch-over.
**NULL is Special:** NULL represents the *absence* of a value (unknown). Thus, `NULL = NULL` is false. You must use `IS NULL` because two unknowns are not necessarily equal.
**ACID:** 
- Atomicity: "All or nothing" operations (Transactions).
- Consistency: DB rules (foreign keys, constraints) remain valid before and after.
- Isolation: Concurrent transactions don't interleave unexpectedly.
- Durability: Once committed, data survives crashes.
**Schema Migrations:** Managed through version-controlled files (e.g., Flyway, Liquibase, Alembic) containing 'up' and 'down' SQL scripts applied sequentially during deployment pipelines.
**Lazy Loading:** Loading related objects (e.g., `user.orders`) only when accessed. Useful to avoid fetching unnecessary data, but leads to the N+1 problem.
**N+1 Problem:** Querying a list of N objects, then querying relationships for each object individually (1 + N queries). Fix it via Eager Loading (SQL `JOIN` or `IN` clauses) during the initial fetch.
**Slowest Queries:** Use DB-native tools (PostgreSQL `pg_stat_statements`, MySQL `slow_query_log`), execution plans (`EXPLAIN ANALYZE`), or Application Performance Monitoring (Datadog/NewRelic).
**Normalization:** Eliminating redundancy (3NF). Not always needed—denormalization is used in Data Warehousing (OLAP) and high-read/low-write scenarios to avoid expensive JOINs.
**Blue/Green Deployment (DBs):** Complex because the DB schema must support both versions of the application concurrently. Deploy new schema with backward compatibility (add column, don't delete/rename yet), deploy Green code, migrate data/verify, switch traffic, then drop old columns later.

## NoSQL

**Eventual Consistency:** A guarantee that, given enough time without new updates, all replicas of a database will converge to the same state. It trades immediate consistency for high availability.
**CAP Theorem:** In a network Partition (P), choose Consistency (C - every read gets most recent write) or Availability (A - every request receives a response). 
- AP: Cassandra, DynamoDB (always takes writes, syncs later).
- CP: MongoDB, HBase, Redis (blocks writes/reads if primary is lost to ensure consistency).
- CA: Single node RDBMS (fails completely during a partition).
**NoSQL Rise:** Caused by massive data volume (Big Data), agile schemas, and the need to scale out horizontally on cheap commodity hardware rather than scaling up expensive monoliths.
**NoSQL and Scalability:** Relational DBs scale *up* (bigger CPU/RAM) because JOINs and ACID are hard to distribute across networks. NoSQL scales *out* via partitioning (sharding) keys and replication without strict ACID guarantees.
**Document vs Relational DBs:** Use Document (MongoDB) for unstructured, rapidly changing schemas, hierarchical data, or storing raw JSON. Use Relational (MySQL) when data is highly structured, requires ACID compliance, and relationships (JOINs) are complex and critical.