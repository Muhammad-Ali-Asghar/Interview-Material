type: Atomic_Note
tags: [system-design, fault-tolerance, reliability, distributed-systems, interview-prep]
links: ["[[20260525_System_Design_Fundamentals]]", "[[20260525_Scalability_Patterns]]", "[[Index_System_Design]]"]

# Fault Tolerance — Designing Systems That Survive Failure

> Context: What is fault tolerance, and what are the concrete patterns for ensuring a system continues operating when components fail?

From the perspective of **Michael Nygard** (author of *Release It! — Design and Deploy Production-Ready Software*), fault tolerance is not about preventing failures — that is impossible. Every component will fail. The question is whether your system *survives* that failure or cascades it into a full outage.

Fault tolerance means the system degrades gracefully rather than collapses catastrophically. The patterns below are the industry standard toolkit for achieving this.

---

## 1. The Fundamental Principle: Assume Failure

Every line of distributed code should be written assuming the target service, network, or disk will fail. This is the foundation of the **Fallacies of Distributed Computing** (the network is not reliable, latency is not zero, etc.).

Fault tolerance is not a feature you add at the end. It is a *design constraint* baked into every component from the start.

---

## 2. The Fault Tolerance Pattern Catalog

### Pattern 1: Redundancy (The Eliminate-Single-Point-of-Failure Pattern)

Run multiple copies of every critical component so one failure does not take down the system.

| Component | Single Point of Failure? | Redundancy Strategy |
|-----------|-------------------------|-------------------|
| Web server | Yes | Run N servers behind a load balancer. If one dies, traffic routes to the others. |
| Database | Yes | Primary + replicas. If primary dies, promote a replica (failover). |
| Load balancer | Yes | Run two load balancers in active-passive mode with a floating IP. |
| Data center / region | Yes (for cloud) | Deploy across multiple availability zones (AZs) within a region, or multiple regions. |

**AWS Approach**: Deploy across 3 AZs. Each AZ is an independent data center with independent power, cooling, and networking. If one AZ goes down, the other two handle the traffic.

**Redundancy alone is not enough** — you need **automatic failover** to actually use the redundant component.

---

### Pattern 2: Health Checks & Load Balancer Draining

The load balancer must know which servers are alive before sending traffic to them.

```
LB → pings GET /health on each server every 5 seconds
    → 200 OK → route traffic
    → timeout or 500 → remove from pool, stop routing
    → after N failures → mark as DEAD, alert operator
```

**Health check endpoints should verify real dependencies**, not just return 200:
```java
GET /health
{
    "status": "OK",
    "database": "connected",    // Checked the DB pool
    "cache": "connected",       // Checked Redis
    "queue_depth": 142          // Warn at 1000, critical at 5000
}
```

**Draining**: When a server is shutting down (deploy, scaling in), the load balancer should stop sending *new* requests but let in-flight requests finish. This prevents dropped requests during rolling updates.

---

### Pattern 3: Circuit Breaker (Prevent Cascade Failure)

When a downstream service is failing, stop calling it — fail fast instead of waiting for timeouts and exhausting resources.

```
Normal state:
  Caller → Service (200 OK) → Circuit: CLOSED

After 5 consecutive failures:
  Caller → Service (timeout) → Circuit: OPEN
  Subsequent calls fail immediately (no network call)

After 30-second cooldown:
  Caller → Service (probe 1 request) → Circuit: HALF-OPEN
  If probe succeeds → Circuit: CLOSED
  If probe fails → Circuit: OPEN (reset cooldown timer)
```

**Why you need this**: Without a circuit breaker, when Service B is slow, Service A's threads pile up waiting for B to respond. A's connection pool exhausts. Now other features in A that don't even use B are also broken. The failure *cascades*.

**Code sketch**:
```python
circuit = CircuitBreaker(failure_threshold=5, cooldown_seconds=30)

def call_downstream():
    if not circuit.allow_request():
        return fallback_response()  # Don't even try

    try:
        response = http.post("https://service-b/...")
        circuit.record_success()
        return response
    except TimeoutError:
        circuit.record_failure()
        return fallback_response()
```

---

### Pattern 4: Retry with Exponential Backoff & Jitter

When a call fails due to a transient error (network blip, DB pool exhaustion momentarily), retry — but do not retry immediately.

```java
int maxRetries = 3;
int baseDelay = 100; // milliseconds

for (int i = 0; i < maxRetries; i++) {
    try {
        return callService();
    } catch (TransientException e) {
        if (i == maxRetries - 1) throw e;  // Last retry — propagate
        int delay = baseDelay * (int)Math.pow(2, i);  // 100ms, 200ms, 400ms
        delay += random(0, delay);  // Add jitter — prevents thundering herd
        Thread.sleep(delay);
    }
}
```

**Why jitter matters**: If 1000 requests fail simultaneously and all retry after exactly 200ms, they all hit the service at exactly the same time, overloading it again. Random jitter spreads the retries, giving the service time to recover.

**What NOT to retry**: 4xx errors (bad request, unauthorized — the client is wrong, retrying won't help). Only retry 5xx errors (server fault, transient).

---

### Pattern 5: Timeouts (The Fail-Fast Pattern)

Every outbound call must have a timeout. Without one, a slow dependency will exhaust your threads.

```python
# BAD — no timeout, hangs forever
response = http.post("https://service-b/process")

# GOOD — bounded wait
response = http.post("https://service-b/process", timeout=500)  # 500ms
```

**Rule of thumb**: Set timeouts at **2x the P99 latency** of the downstream service. If Service B's P99 is 200ms, set your timeout to 400ms. This tolerates normal slowness without waiting forever for a dead service.

**Timeout cascades**: If Service A (timeout: 2s) calls Service B (timeout: 2s) which calls Service C (timeout: 2s), a C failure can take 6s to propagate back to A. Timeouts should decrease as you go downstream (e.g., A: 500ms, B: 300ms, C: 100ms).

---

### Pattern 6: Bulkhead (Resource Isolation)

Partition your resources so a failure in one part of the system does not starve another part.

Named after ship bulkheads — if one compartment floods, the water stays contained and the ship stays afloat.

```java
// BAD — one shared thread pool for all downstream calls
ExecutorService sharedPool = Executors.newFixedThreadPool(20);
sharedPool.submit(() -> callPaymentService());
sharedPool.submit(() -> callInventoryService());  // Both compete for 20 threads
// If PaymentService slows down, all 20 threads block on Payment.
// Inventory calls cannot proceed even though InventoryService is healthy.
```

```java
// GOOD — isolated thread pools
ExecutorService paymentPool = Executors.newFixedThreadPool(10);
ExecutorService inventoryPool = Executors.newFixedThreadPool(10);

paymentPool.submit(() -> callPaymentService());
inventoryPool.submit(() -> callInventoryService());
// Payment can exhaust its 10 threads without affecting Inventory at all.
```

**Service-level bulkheading**: Run critical and non-critical features in separate processes. If the "recommendation engine" crashes, the "checkout" flow should not be affected.

---

### Pattern 7: Graceful Degradation (Partial Functionality)

When a non-critical dependency fails, serve a degraded response instead of failing entirely.

| Missing dependency | Degraded behavior |
|-------------------|------------------|
| Recommendation engine | Hide the "Recommended for You" section |
| User avatar store | Show a default silhouette |
| Trending topics cache | Serve cached copy (even if 10 min stale) |
| Full-text search | Fall back to basic DB LIKE query |

**In code**:
```python
def get_homepage(user_id):
    try:
        recommendations = recommendation_service.get(user_id)
    except ServiceUnavailable:
        recommendations = []  # Graceful degradation — empty section

    return render_homepage(recommendations=recommendations)
```

**The key decision**: You must decide *before* the outage what is critical and what is optional. Otherwise, an overloaded recommendation service will take down your entire homepage.

---

### Pattern 8: Chaos Engineering (Proving Tolerance)

Intentionally inject failures into production to verify your fault tolerance works.

| Tool | What it does |
|------|-------------|
| **Chaos Monkey** (Netflix) | Randomly kills production instances during business hours |
| **Latency Monkey** | Injects artificial delays between services |
| **Conformity Monkey** | Finds instances that don't match the standard config and kills them |

**The principle**: If you have never seen a component fail in production, you do not know if your fault tolerance actually works. Test it when you are ready, not when a real failure hits at 3 AM.

---

## 3. The Common Failure Modes

Interviewers love asking: "What can go wrong?" Here is the full catalog:

| Failure | What happens | Which pattern prevents it |
|---------|-------------|-------------------------|
| **Server crash** | One of 10 web servers dies mid-request | Redundancy + health check (load balancer routes away) |
| **Slow dependency** | Service B takes 30s to respond | Timeout + circuit breaker |
| **Cascade** | B is slow → A's threads pile up → A crashes → C loses A | Bulkhead + circuit breaker |
| **Network partition** | East and West regions cannot talk | Graceful degradation (serve stale local data) |
| **Thundering herd** | Cache expires → 10,000 requests hit DB simultaneously | Retry jitter + early caching in request path |
| **Data corruption** | Bad deployment writes wrong data | Redundancy (point-in-time recovery from replica) |
| **Resource exhaustion** | Connection pool, disk, memory all used up | Bulkhead + monitoring + auto-scaling |

---

## 4. The Interview Answer Template

For any system design question about "how do you handle failures," follow this structure:

1. **Classify the failure**: Is it a crash (server dies), a slowdown (server is alive but slow), or a corruption (server returns bad data)?
2. **Defend at each layer**: Load balancer health checks detect crashes. Circuit breaker detects slowdowns. Checksums/data validation detects corruption.
3. **Show the recovery path**: "When the failed component recovers, the circuit breaker probes it with HALF-OPEN requests, health checks re-register it with the load balancer, and the client libraries start routing traffic to it again."

---

## 5. The One-Sentence Takeaway

*"Fault tolerance is not about preventing failures — everything fails. It is about containing the blast radius: circuit breakers stop cascades, bulkheads isolate resources, timeouts bound waiting, and graceful degradation lets the rest of the system keep working while a component recovers."*
