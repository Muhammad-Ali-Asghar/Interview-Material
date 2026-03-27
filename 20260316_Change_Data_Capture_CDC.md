type: Atomic_Note
tags: [data-engineering, event-driven-architecture, databases, microservices]
links: ["[[20260316_Databases_and_NoSQL]]", "[[20260316_Distributed_Systems_and_Architecture]]", "[[Index_Data_Engineering]]"]

# Change Data Capture (CDC)

> Context: What is CDC and how do we implement it in modern distributed systems?

From Martin Kleppmann's perspective on designing data-intensive applications, databases should not be viewed as static repositories, but as an ever-growing stream of events. Change Data Capture (CDC) is the architectural pattern that makes this stream visible and consumable.

## What is CDC?
Change Data Capture (CDC) is a software design pattern used to track, capture, and deliver changes made to data in a database (inserts, updates, deletes) in real-time or near real-time. 

Instead of downstream systems querying the database periodically to ask "what changed?", the database proactively streams events saying "this exact row was just updated to this new value."

**Common Use Cases:**
1. **Microservices (CQRS):** Keeping a read-optimized NoSQL database (like Elasticsearch or Redis) synchronized with a relational write-database (like PostgreSQL).
2. **Data Warehousing / Data Lakes:** Continuously piping operational data into Snowflake or BigQuery without running heavy nightly batch ETL jobs.
3. **Cache Invalidation:** Instantly expiring a Redis cache key when the underlying database row changes.

## How to Implement CDC

There are three primary ways to implement CDC, ordered from most primitive to the industry gold-standard:

### 1. Query-Based (Polling)
You add an `updated_at` timestamp or a `version` integer to every table. A background worker periodically queries: `SELECT * FROM users WHERE updated_at > last_checked_time`.
- **Pros:** Extremely simple to implement; works with any database.
- **Cons:** High latency (you only know about changes when you poll). Places heavy read-load on the primary database. **Crucially, it cannot track "hard deletes"** (if a row is deleted, it's gone, so the polling query won't see it).

### 2. Trigger-Based
You write database triggers (`AFTER INSERT, UPDATE, DELETE`) that write the change event into a secondary "audit" or "outbox" table in the same database. A worker then reads from this outbox table.
- **Pros:** Captures hard deletes. Captures intermediate states (if a row is updated 3 times between polls, you see all 3 events).
- **Cons:** Triggers run synchronously with the original transaction. This adds massive overhead to your primary write operations and tightly couples your database to your eventing logic.

### 3. Log-Based (The Gold Standard)
Every modern database maintains a transaction log for crash recovery and replication (e.g., **WAL** in PostgreSQL, **Binlog** in MySQL, **Oplog** in MongoDB). Log-based CDC invisibly reads these log files *after* the transaction is committed, parses the bytes into a structured JSON event, and publishes it to a message broker like Apache Kafka.
- **Pros:** Zero performance impact on the database's primary query engine. Captures everything in exact chronological order (including deletes and schema changes). Ultra-low latency.
- **Cons:** Complex infrastructure to set up.

**How to implement Log-Based CDC today:**
You rarely write this from scratch. The industry standard open-source tool is **Debezium**.
1. You deploy Debezium (usually inside Kafka Connect).
2. You point Debezium to your PostgreSQL/MySQL database.
3. Debezium pretends to be a replica database, reads the transaction log, and pipes the `INSERT/UPDATE/DELETE` events directly into Kafka topics.
4. Your downstream microservices subscribe to those Kafka topics and react to the data changes in real time.

*(Alternatively, fully managed cloud solutions exist: AWS Database Migration Service (DMS) or fully managed connectors in Confluent Cloud).*