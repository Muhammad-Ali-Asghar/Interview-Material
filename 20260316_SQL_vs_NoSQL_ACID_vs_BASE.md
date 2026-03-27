type: Atomic_Note
tags: [databases, nosql, sql, cap-theorem, eventual-consistency, system-design]
links: ["[[20260316_ACID_Properties_Deep_Dive]]", "[[20260316_Databases_and_NoSQL]]", "[[Index_Database_Internals]]"]

# SQL vs NoSQL: ACID vs BASE (Eventual Consistency)

> Context: Is NoSQL (and its abandonment of ACID guarantees) a mistake, or a necessary evolution of system design compared to strict relational SQL databases?

From the perspective of **Eric Brewer** (creator of the CAP Theorem) and modern distributed systems architects, the shift from strict SQL (ACID) to NoSQL (BASE) was not a mistake, nor is one inherently "better" than the other. They serve fundamentally different purposes driven by the physical limits of hardware and networks at scale.

## 1. The Core Trade-off: ACID vs BASE

**SQL Databases (PostgreSQL, MySQL)** guarantee **ACID** (Atomicity, Consistency, Isolation, Durability). 
They are designed to be a single source of absolute truth. If a bank transfer occurs, it must be perfectly consistent immediately.

**NoSQL Databases (Cassandra, DynamoDB, MongoDB)** generally operate under **BASE**:
- **B**asically **A**vailable: The system guarantees a response for any request (even if the data is slightly stale).
- **S**oft State: The state of the system may change over time, even without input, because nodes are constantly syncing in the background.
- **E**ventual Consistency: Given enough time without new updates, all nodes will eventually hold the same data.

## 2. Why NoSQL was Necessary (The Scaling Problem)

In 2008, companies like Amazon, Facebook, and Google hit the physical limits of single-server hardware. A single PostgreSQL database simply could not handle 10 million writes per second, no matter how much RAM they bought (Scaling Up). 

To survive, they had to **Scale Out** (distribute the database across hundreds of cheap commodity servers).

This immediately invoked the **CAP Theorem**: In a distributed network, if a network link breaks between Server A and Server B (a **P**artition), you must choose:
1. **Consistency (CP):** Stop accepting writes until the network heals, guaranteeing no data conflicts. (The traditional SQL approach).
2. **Availability (AP):** Keep accepting writes on both servers. When the network heals, figure out how to merge the conflicting data later. (The NoSQL approach).

For Amazon's shopping cart, choosing **Consistency** meant rejecting a user's attempt to add an item to their cart if a server went down. This meant losing millions of dollars a minute. Amazon *had* to choose **Availability**. They built DynamoDB to always accept writes (Eventual Consistency), even if it meant occasionally dealing with conflicting shopping cart states.

## 3. The Modern Synthesis (NewSQL)

Today, the line between SQL and NoSQL is blurring.

1. **NoSQL is adding ACID:** Databases like MongoDB (v4.0+) added multi-document ACID transactions because developers realized that writing manual rollback logic in application code was a nightmare.
2. **SQL is adding Scale:** "NewSQL" databases like CockroachDB and Google Spanner utilize atomic clocks and advanced consensus algorithms (Raft/Paxos) to provide strict ACID guarantees *while* scaling horizontally across global data centers.
3. **Polyglot Persistence:** Modern companies don't choose one. They use PostgreSQL for the core financial ledger (where ACID is non-negotiable), Redis for session caching, and Cassandra/DynamoDB for high-throughput user activity logs (where eventual consistency is perfectly fine).