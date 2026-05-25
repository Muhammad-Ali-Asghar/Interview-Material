type: Atomic_Note
tags: [system-design, architecture, patterns, distributed-systems, interview-prep]
links: ["[[20260525_System_Design_Fundamentals]]", "[[20260525_Scalability_Patterns]]", "[[Index_System_Design]]"]

# System Design Patterns Catalog — The Architect's Toolkit

> Context: What are the most common architectural patterns in system design, and when do you apply each one?

From the perspective of **Martin Fowler** (author of *Patterns of Enterprise Application Architecture*) and **Sam Newman** (author of *Building Microservices*), system design patterns are not recipes to be copied — they are responses to specific forces. Each pattern solves a problem but introduces a trade-off. Knowing the catalog means you can name the pattern, explain what problem it solves, and articulate exactly what it costs.

---

## 1. CQRS — Command Query Responsibility Segregation

**Problem**: The same data model is used for both reads and writes, but reads and writes have drastically different access patterns. Writes need normalized, transactional integrity. Reads need denormalized, fast querying.

**Solution**: Split the read model and the write model into separate services, each with its own database schema optimized for its workload.

```
Write Path:
Client → Command Service → Write DB (normalized, 3NF, enforces constraints)

Read Path:
Client → Query Service → Read DB (denormalized, pre-joined, indexed for queries)

Data flows from Write DB → Read DB via events, CDC, or batch sync.
```

**When to use**:
- Read and write workloads are asymmetric (e.g., 1000 reads/sec, 10 writes/sec)
- The read model is complex (joins across 7 tables) — pre-join into a flat view
- Different teams own read and write concerns

**Trade-off**: Eventual consistency between read and write models. The read side may lag behind the write side by milliseconds to seconds. You need infrastructure (event bus, CDC pipeline) to keep them in sync.

**Example**: An e-commerce product catalog. The write side handles inventory updates with strict transactionality. The read side serves a denormalized product view to customers with pre-computed prices, ratings, and stock status.

---

## 2. Event Sourcing

**Problem**: Traditional CRUD stores only the current state. You lose the history of how the state was reached. You cannot audit, replay, or debug past state transitions.

**Solution**: Instead of storing the current state, store an append-only log of every event that occurred. The current state is derived by replaying the events.

```
CRUD approach:
User: { id: 123, name: "Alice", email: "alice@old.com" }
UPDATE users SET email = 'alice@new.com' — old email is gone forever

Event Sourcing approach:
Events for user 123:
  evt1: UserCreated { name: "Alice", email: "alice@old.com" }
  evt2: EmailChanged { from: "alice@old.com", to: "alice@new.com" }
Current state derived by replaying evt1 then evt2:
  → name: "Alice", email: "alice@new.com"
```

**When to use**:
- Full audit trail required (financial transactions, compliance)
- Need to reconstruct past states (legal discovery, debugging)
- Complex business rules that depend on sequence of events

**Trade-off**: The event log grows forever. You need snapshotting to bound replay time. Querying current state requires replaying events or materializing views. Event schema evolution is hard (old events don't change).

**Example**: A banking system. Every transaction on an account is an event. To get the current balance, replay all events. To understand what happened on a specific date, replay up to that date.

---

## 3. Saga Pattern (Distributed Transactions)

**Problem**: In a microservices architecture, a single business operation spans multiple services. Traditional ACID transactions (2-phase commit) do not work across service boundaries — they are slow, fragile, and reduce availability.

**Solution**: Break the distributed transaction into a sequence of local transactions. If one local transaction fails, execute compensating transactions in reverse order to undo the previous ones.

```
Saga: Create Order
  1. Order Service: Create order (PENDING) ✓
  2. Payment Service: Charge card ✓
  3. Inventory Service: Reserve items ✓
  4. Shipping Service: Create shipment ✓
  5. Order Service: Mark order (CONFIRMED) ✓

If step 3 fails (out of stock):
  4. Payment Service: Refund charge (compensating)
  5. Order Service: Mark order (FAILED)
```

**Two flavors**:

| | Choreography (Event-Driven) | Orchestration (Central Coordinator) |
|---|---|---|
| **How** | Each service emits events that trigger the next step | A central Saga orchestrator tells each service what to do |
| **Pro** | Loose coupling, no central point of failure | Easy to understand, track progress, and test |
| **Con** | Hard to trace flow (event spaghetti) | Orchestrator is a single point of failure |
| **When** | Simple chains (3-4 steps) | Complex flows with conditional branching |

**Trade-off**: No isolation. Other services can see intermediate states (order is PENDING, payment already charged, inventory reserved — but the order might fail). You need semantic compensation — the refund must be idempotent and correct.

---

## 4. Strangler Fig Pattern (Incremental Migration)

**Problem**: You need to replace an old monolithic system with a new one, but a big-bang rewrite is too risky and would take too long.

**Solution**: Gradually replace pieces of the old system with new services. Route traffic to the new services for specific features. Once a feature is fully migrated, remove the old code.

```
Phase 1: Route /search to new service (old still handles search for fallback)
         Old monolith: [auth] [search] [checkout] [payments]
         New service:              [search]
Phase 2: Route /checkout to new service
         Old monolith: [auth] [x-search-x] [checkout] [payments]
         New service:              [search]  [checkout]
Phase 3: Auth and payments migrated
         Old monolith: [x-auth-x] [x-search-x] [x-checkout-x] [x-payments-x]
         → Shut down monolith
```

**Named after**: A strangler fig vine that grows around a tree, gradually replacing it until the original tree dies and the vine stands on its own.

**When to use**: Legacy system migration where risk must be managed. Never do a "rewrite from scratch" — always strangle piece by piece.

---

## 5. Queue-Based Load Leveling (Buffer Peaks)

**Problem**: Traffic arrives in spikes. Your backend cannot handle the peak load without over-provisioning.

**Solution**: Insert a queue between the producer and consumer. The producer writes to the queue as fast as it wants. The consumer drains the queue at its own pace.

```
Spiky traffic → [Queue (buffer)] → Worker pool (steady processing)
```

**When to use**: Known traffic spikes (Black Friday, ticket sales, launch day), operations that can tolerate delay (email, image processing, report generation).

**Trade-off**: Adds latency. The processing delay increases as the queue grows. You need monitoring on queue depth and consumer lag.

---

## 6. Throttling / Rate Limiting

**Problem**: A single client (or group of clients) can overwhelm your system with excessive requests, degrading service for all other clients.

**Solution**: Limit the number of requests a client can make in a given time window.

| Algorithm | How it works | Best for |
|-----------|-------------|----------|
| **Token Bucket** | Tokens refill at a fixed rate. Each request consumes a token. If the bucket is empty, reject. | Bursty traffic that stays within a long-term average |
| **Leaky Bucket** | Requests enter a queue and are processed at a fixed rate. Excess requests are discarded. | Smoothing out traffic spikes |
| **Fixed Window** | Count requests per minute. Reset counter at the start of each minute. | Simple, but allows bursts at window boundaries |
| **Sliding Window Log** | Track timestamps of each request. Count requests in the last N seconds. | Very accurate, but memory-intensive |

**When to use**: Public APIs, login endpoints (brute force protection), any shared resource that must be fair.

---

## 7. Materialized View / Precomputation

**Problem**: A query is too expensive to run in real time (joins across 10 tables, aggregation over millions of rows).

**Solution**: Precompute the result when the data changes and store it in a query-optimized table. Reads are O(1) table lookups.

**Example — Twitter timeline**: Instead of joining `tweets JOIN follows JOIN users` for every user's timeline request:
1. When Alice posts a tweet, write the tweet to every follower's timeline (a precomputed list)
2. When Bob views his timeline, just read the precomputed list — O(1)

**Trade-off**: Write amplification. One tweet = N follower timeline writes. Fan-out-on-write vs fan-out-on-read is one of the most fundamental trade-offs in system design.

---

## 8. The Pattern Selection Matrix

| Problem | Pattern | Key trade-off |
|---------|---------|--------------|
| Read/write imbalance | CQRS | Eventual consistency |
| Audit trail needed | Event Sourcing | Infinite event log |
| Distributed transaction | Saga | No isolation, compensating logic |
| Legacy migration | Strangler Fig | Dual-run cost (running old + new parallel) |
| Traffic spikes | Queue-Based Load Leveling | Added latency |
| Client abuse | Throttling | Potential false positives (legitimate users blocked) |
| Expensive queries | Materialized View | Write amplification |
| Service-to-service failure | Circuit Breaker | Stale data during recovery |
| Slow resource access | Cache-Aside | Stale data within TTL window |

---

## 9. The Interview Answer Template

When an interviewer asks "How would you design X?", the patterns you choose are your argument. Never name a pattern without the force it addresses:

> *"I'd use CQRS here because the read and write workloads are highly asymmetric — we get 1000 reads for every write. The trade-off is that reads may lag behind writes by a few hundred milliseconds, which is acceptable for this use case because [reason]."*

The interview is won or lost in the trade-off articulation, not the pattern name.

---

## 10. The One-Sentence Takeaway

*"System design patterns are responses to specific forces — CQRS for read/write asymmetry, Saga for distributed transactions, Circuit Breaker for cascade failures, Strangler Fig for safe migrations. Name the pattern, name the force, and name the trade-off — in that order."*
