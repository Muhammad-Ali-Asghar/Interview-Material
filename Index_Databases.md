type: Structure_Note
tags: [databases, index, sql, nosql, interview-prep]
links: ["[[20260316_Databases_and_NoSQL]]", "[[20260316_ACID_Properties_Deep_Dive]]", "[[20260316_SQL_Interview_Core_Concepts]]", "[[20260525_Views_vs_Materialized_vs_StoredProcedures]]", "[[Index_Interview_Prep]]"]

# Index — Databases & Storage

> Entry point for all database-related notes in this knowledge base.

## Core Database Theory

| Note | What it answers |
|------|----------------|
| [[20260316_Databases_and_NoSQL]] | SQL vs NoSQL overview, CAP theorem |
| [[20260316_ACID_Properties_Deep_Dive]] | Atomicity, Consistency, Isolation, Durability — mechanical truth |
| [[20260316_SQL_vs_NoSQL_ACID_vs_BASE]] | CAP theorem, ACID vs BASE tradeoffs in distributed systems |
| [[20260316_Multi_Version_Concurrency_Control]] | How MVCC enables concurrent reads and writes without locks |
| [[20260316_Database_Normalization_With_Example]] | 1NF, 2NF, 3NF with a solved example |
| [[20260316_Denormalization_OLAP_vs_OLTP]] | When and why to denormalize for analytics vs transactions |

## SQL & Query Patterns

| Note | What it answers |
|------|----------------|
| [[20260316_SQL_Interview_Core_Concepts]] | Joins, aggregates, window functions, subqueries cheatsheet |
| [[20260316_Data_Structures_in_SQL]] | Arrays and complex data structures inside SQL |
| [[20260525_Views_vs_Materialized_vs_StoredProcedures]] | The mechanical difference between views, materialized views, and stored procedures |

## Stored Procedures & Domain Logic

| Note | What it answers |
|------|----------------|
| [[20260316_Domain_Logic_in_Stored_Procedures]] | Pros and cons of putting business logic in the database |
| [[20260316_Stored_Procedures_Delimiters]] | Why MySQL requires `DELIMITER` for procedure definitions |
| [[20260316_Updating_Stored_Procedures]] | Safe deployment of stored procedure changes (expand-and-contract) |

## Scaling & Performance

| Note | What it answers |
|------|----------------|
| [[20260316_Sharding_vs_Partitioning]] | Vertical/horizontal partitioning vs distributed sharding |
| [[20260316_N_Plus_1_Problem_Java]] | The ORM performance trap and how to fix it |
| [[20260316_Change_Data_Capture_CDC]] | Streaming database changes to other systems |

## Caching

| Note | What it answers |
|------|----------------|
| [[20260316_Caching_Strategies_Redis_Memcached_HTTP]] | HTTP, Redis, Memcached caching strategies |
| [[20260316_Redis_Cluster_vs_Memcached]] | Single-threaded Redis vs multi-threaded Memcached scalability |
| [[20260316_Caching_Non_Idempotent_Requests]] | Caching POST/PATCH requests |
| [[20260316_Cache_Invalidation_Collections]] | Cross-URI cache invalidation for REST collections |
