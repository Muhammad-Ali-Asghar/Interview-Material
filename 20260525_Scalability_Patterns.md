type: Atomic_Note
tags: [system-design, scalability, architecture, distributed-systems, interview-prep]
links: ["[[20260525_System_Design_Fundamentals]]", "[[20260525_Fault_Tolerance_Patterns]]", "[[Index_System_Design]]"]

# Scalability Patterns — Handling 10x Without Rewriting

> Context: What does it mean for a system to scale, and what are the concrete patterns for handling growth from 1,000 to 100 million users?

From the perspective of **Martin Kleppmann** (author of *Designing Data-Intensive Applications*), scalability is not a binary property — a system is not "scalable" or "not scalable." Scalability means: *if you grow a particular load parameter, what do you need to change to keep performance acceptable?* The answer defines your scaling strategy.

There are exactly two ways to scale: **vertical** (bigger machine) and **horizontal** (more machines). Everything below is a refinement of one of these.

---

## 1. The Two Axes of Scaling

| | Vertical (Scale Up) | Horizontal (Scale Out) |
|---|---|---|
| **How** | Add more RAM, faster CPU, SSD to one machine | Add more machines behind a load balancer |
| **Limit** | Physical — there is only one machine | Theoretical — you can add machines indefinitely |
| **Cost** | Hits diminishing returns (top-end hardware is exponentially expensive) | Linear-ish (commodity hardware) |
| **Complexity** | Zero — the app doesn't change | High — must handle distributed state, coordination, partial failure |
| **When to use** | Stateful components (databases) that are hard to shard | Stateless workloads, read replicas, microservices |
| **Fallacy** | "I'll just get a bigger server" works until ~$100K/year | "I'll just add more nodes" works only if the workload is partitionable |

**The hard truth**: Every system starts vertical (it's simpler). Every system eventually goes horizontal (physics wins). The trick is knowing *when* to switch.

---

## 2. The Fundamental Constraint: Stateless vs Stateful

Scalability is easy for stateless components and hard for stateful ones.

### Stateless Services (Trivially Scalable)

Any service that does not store data can scale horizontally by adding more copies behind a load balancer:

```
Client → Load Balancer → [App Server 1, App Server 2, ..., App Server N]
```

No coordination needed. Each request is independent. If you have 1,000 requests/sec and each server handles 200/sec, run 5 servers. At 10,000 req/s, run 50 servers.

**What makes a service stateless**: Session data is stored in an external cache (Redis), not in the server's memory. File uploads go directly to S3. No local disk state.

### Stateful Services (Hard to Scale)

Databases, caches, and queues must coordinate state across nodes. This is where all scalability patterns live.

---

## 3. Database Scaling Patterns

The database is always the bottleneck. Here are the patterns to unblock it.

### Pattern A: Read Replicas (Scale Reads)

Separate read traffic from write traffic so the primary database is not overwhelmed by queries.

```
Clients → Primary DB (writes)
        → Read Replica 1 (reads)
        → Read Replica 2 (reads)
        → Read Replica N (reads)
```

**Trade-off**: Read replicas may lag behind the primary. If your app reads data it just wrote, it might see stale data (read-after-write inconsistency).

**When to use**: Read-heavy workloads (social feeds, content sites). A typical read/write ratio is 10:1.

### Pattern B: Sharding (Scale Writes)

Split data across multiple databases by a shard key so no single database holds all the write load.

```
User IDs 0–10M → Shard 1 (DB: europe-west1)
User IDs 10M–20M → Shard 2 (DB: us-east1)
User IDs 20M–30M → Shard 3 (DB: asia-east1)
```

**The shard key is the most important decision you will make**:
- **Good**: `user_id` — queries for a user hit exactly one shard
- **Bad**: `timestamp` — the latest hour's data piles onto a single "hot shard"
- **Terrible**: Making a shard key that cannot be changed (resharding is a painful operational nightmare)

**Trade-off**: Cross-shard queries are impossible (or very slow). You lose ACID guarantees across shards. Adding shards (resharding) requires moving huge amounts of data.

### Pattern C: Vertical Partitioning (Split by Table Group)

Put different tables on different databases. Not true sharding — more like "split by concern."

```
User profiles → DB A
Tweets → DB B
Analytics → DB C
```

### Pattern D: Materialized Views & Denormalization

Precompute expensive joins and store the result as a table. Instead of joining `tweets JOIN users JOIN likes` on every timeline read, precompute the timeline every time a tweet is posted and store it as a flat table.

**Trade-off**: Write amplification. Every tweet write now updates N timeline rows.

---

## 4. Caching Patterns

Caching reduces database load by storing frequently accessed data in faster storage (RAM).

### Cache-Aside (Lazy Loading)

```python
def get_user(user_id):
    user = cache.get(f"user:{user_id}")
    if not user:                              # Cache miss
        user = db.query("SELECT * FROM users WHERE id = ?", user_id)
        cache.set(f"user:{user_id}", user, ttl=3600)  # Fill cache
    return user
```

**Strengths**: Resilient — if cache goes down, the DB still works. Only caches what is requested (no wasted memory).
**Weakness**: Cache misses spike under load on cold start (thundering herd problem).

### Write-Through

```python
def update_user(user_id, data):
    cache.set(f"user:{user_id}", data)   # Write to cache first
    db.update("users", data, "id = ?", user_id)  # Cache writes through to DB
```

**Strengths**: Cache is always consistent with the database. Read misses are rare.
**Weakness**: Every write operation is slower (must wait for DB write).

### Write-Behind (Write-Back)

```python
def update_user(user_id, data):
    cache.set(f"user:{user_id}", data)   # Write to cache
    queue.enqueue(WriteTask(user_id, data))  # Queue the DB write
# Background worker drains the queue and writes to DB asynchronously
```

**Strengths**: Extremely fast writes. Can batch DB writes.
**Weakness**: If cache dies before the worker writes, data is lost. Requires a durable queue for reliability.

### Cache Invalidation Strategies

| Strategy | How it works | Risk |
|----------|-------------|------|
| **TTL** | Data expires after N seconds | Stale data served for up to N seconds |
| **Explicit invalidation** | Delete/update cache key when data changes | Cache and DB can race (stale write problem) |
| **Versioned keys** | `user:v2:123` — update to v3 on write | Callers must know the current version |

---

## 5. Load Balancing Patterns

Distribute incoming traffic across multiple servers.

| Algorithm | How it works | Best for |
|-----------|-------------|----------|
| **Round Robin** | Requests cycle through servers in order | Servers with identical capacity |
| **Least Connections** | Send to server with fewest active connections | Uneven workloads, long-lived connections |
| **IP Hash** | Hash client IP → always route to the same server | Session stickiness (avoid if using stateless services) |
| **Weighted** | Servers with more CPU/RAM get more traffic | Heterogeneous server fleet |

**Front your load balancer with a DNS round-robin** to spread traffic across multiple load balancers — otherwise the load balancer itself becomes a single point of failure.

---

## 6. Asynchronous Processing (Queue-Based Decoupling)

Turn synchronous requests into background jobs so the user gets a fast response and the heavy work happens later.

```python
# Synchronous (bad for heavy work):
def process_video(request):
    video = transcode(request.file)  # Takes 30 seconds — user waits
    return "done"

# Asynchronous (good):
def upload_video(request):
    job_id = queue.enqueue("transcode", request.file)
    return {"status": "processing", "job_id": job_id}
# Worker pool picks up the job and processes it in the background
```

**When to use**: Email sending, image/video processing, report generation, notification delivery, any operation that takes >200ms.

**Queue technologies**: RabbitMQ (reliable, AMQP), Kafka (high-throughput, replayable), AWS SQS (managed, infinite scale), Redis (lightweight, best-effort).

---

## 7. CDN (Content Delivery Network)

Distribute static content to edge servers close to users so they don't hit your origin servers.

**What goes on a CDN**: Images, CSS, JS, video, HTML (if static), API responses (if cacheable).

**What does NOT go on a CDN**: Personalized content, authenticated API responses, real-time data.

---

## 8. The Scaling Checklist (Interview Answer Template)

When an interviewer asks "How do you scale this?", go through this checklist in order:

| Layer | Pattern | Ask yourself |
|-------|---------|-------------|
| **App** | Stateless servers + load balancer | Can I just add more copies? |
| **Cache** | Cache-aside, Redis/Memcached | Which queries hit the DB the most? |
| **DB reads** | Read replicas | Is the DB CPU-bound on SELECT queries? |
| **DB writes** | Sharding, partitioning | Is one DB handling all write load? |
| **Async** | Queue + workers | Is any operation slow enough to defer? |
| **Static content** | CDN | Are users downloading the same bytes repeatedly? |
| **Geo-distribution** | Multi-region deployment | Are users geographically far from your servers? |

**The mechanical truth**: Never propose sharding until you have exhausted caching and read replicas. Sharding is the nuclear option — it adds enormous complexity (cross-shard queries, resharding, distributed transactions). Caching and replicas handle 90% of scale problems with 10% of the complexity.

---

## 9. The One-Sentence Takeaway

*"Scalability is about identifying the bottleneck — usually the database — and applying patterns in order of increasing complexity: first make services stateless, then cache aggressively, add read replicas, move to async processing, and only then consider sharding or full geo-distribution."*
