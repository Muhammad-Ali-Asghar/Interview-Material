type: Atomic_Note
tags: [architecture, distributed-systems, concurrency, microservices]
links: ["[[20260316_Software_Engineering_Knowledge_Map]]", "[[Index_Architecture]]"]

# Distributed Systems & Architecture

> Context: High-density answers for distributed architectures, concurrency, and system design.

## Concurrency
**Why Concurrency?** Multicore CPUs necessitate concurrency to fully utilize hardware; single-threaded execution cannot run tasks simultaneously. UI threads must remain non-blocking while background tasks execute.
**Testing Concurrency:** Difficult due to non-deterministic execution (threads interleave randomly depending on OS scheduling). Bugs (race conditions) might happen once in a million runs.
**Race Conditions:** Example: Thread A reads balance 100, Thread B reads balance 100. Both add 50, both write 150. Correct value should be 200.
**Deadlocks:** A cycle of dependency: Thread A locks Resource X waiting for Y. Thread B locks Resource Y waiting for X. Both block forever.
**Process Starvation:** A low-priority process is perpetually bypassed because higher-priority processes keep arriving and taking CPU time.
**Wait-Free Algorithms:** Data structures that guarantee every thread makes progress in a finite number of steps regardless of the status of other threads.

## Distributed Systems
**Testing DS:** Unit tests, integration tests, end-to-end testing with mock services, fault-injection (Chaos Monkey), load testing, and contract testing (Pact).
**Async Communication:** When the sender doesn't need an immediate response (e.g., email dispatch, image processing, log aggregation). Promotes decoupling.
**RPC Pitfalls:** Treating a network call identically to a local method call hides latency, network failures, and serialization costs.
**DS Design Contexts:** Closed/Secure Network (Enterprise Intranet) focuses on high throughput and consistency. Public/Geo-Distributed focuses on CDN caching, geo-routing, SSL termination, rate-limiting, and eventual consistency (CAP).
**Fault Tolerance:** Circuit breakers (stop calling failing services), retries with exponential backoff, fallbacks (default data), bulkheads (isolate resources), and load balancing with health checks.
**Failures & Partitions:** Retry logic for transient failures, DLQs (Dead Letter Queues) for permanent ones. Network partitions require reconciliation mechanisms like vector clocks, CRDTs, or Last-Write-Wins timestamps (e.g., Cassandra).
**Fallacies of Distributed Computing:** 1. The network is reliable. 2. Latency is zero. 3. Bandwidth is infinite. 4. The network is secure. 5. Topology doesn't change. 6. There is one administrator. 7. Transport cost is zero. 8. The network is homogeneous.
**Req/Reply vs Pub/Sub:** Req/Reply for synchronous actions (get user profile). Pub/Sub for event broadcasting where multiple independent systems react (e.g., `UserCreated` triggers email, billing, analytics).
**Implementing Transactions:** Use the Saga pattern. Instead of locking across services (Two-Phase Commit), execute local transactions sequentially. If one fails, execute compensating transactions (undo actions) in reverse order.

## Architecture
**No Cache:** When data is highly sensitive (PII), constantly changing, or the cost of serving stale data is critical (e.g., stock market trading, bank balances).
**Event-Driven Architecture (EDA):** Components react to events asynchronously. Highly scalable because producers don't block waiting for consumers.
**Readability:** Meaningful names, consistent indentation, single responsibility functions, lack of nested `if` statements, minimal side effects. Code is read 10x more than written.
**Emergent Design vs Evolutionary Architecture:** Emergent design lets internal structure evolve via continuous refactoring (agile). Evolutionary architecture means the system is built to support constant change (microservices, fitness functions).
**Scale-Out vs Scale-Up:** Scale Up (Vertical): Add RAM/CPU. Simple, but hits hardware limits and single point of failure. Scale Out (Horizontal): Add more servers. Complex (needs load balancers, stateless apps), but infinite ceiling.
**CQRS:** Separates models for reading (Query) and writing (Command). Allows optimizing DB reads independently of writes. Command-Query Separation (CQS) is a method-level principle; CQRS is architectural.
**N-Tier (Multitier):** Pros: Independent scaling, security isolation, decoupled teams. Cons: High latency, complexity of deployment, rigid layered contracts.
**Design for Scalability:** Stateless nodes, distributed caching, async processing, message queues, sharded databases, CDN edge nodes.
**C10K Problem:** Old processes (one thread per connection) exhausted memory. Solved by event-driven, non-blocking asynchronous I/O (epoll, kqueue, Node.js/Nginx architecture).
**P2P Decentralization:** Nodes discover each other via bootstrapping servers, then use Distributed Hash Tables (DHT) like Kademlia to store and retrieve data without a center.
**Vendor Lock-In:** Use generic interfaces, abstract cloud specifics (e.g., S3 vs generic object storage interface), containerize with Docker/Kubernetes rather than using proprietary PaaS logic.
**Pub/Sub Scale:** Managing millions of topics, high latency due to multiple subscribers, tracking message delivery state (ack/nack), and dealing with slow consumers filling up queues.

## SOA & Microservices
**Sagas vs Long-Lived Transactions:** Distributed locks hold resources hostage. Sagas decompose the flow into localized steps with compensating (rollback) actions for failure scenarios.
**SOA vs Microservices:** SOA often relied on centralized Enterprise Service Buses (ESB) integrating massive monoliths. Microservices use "smart endpoints and dumb pipes" (REST/Events) with independent databases per service.
**Versioning/Breaking Changes:** Contract adherence. Add endpoints (v1/v2) rather than mutating existing ones. Don't remove fields; just deprecate them.
**Too Micro:** When network latency overrides processing time, or when a feature requires modifying 5 different services (distributed monolith).
**Pros/Cons of Microservices:** Pros: Independent scaling, polyglot tech stacks, isolated failures, independent deployments. Cons: Operational complexity, distributed tracing, network latency, data consistency challenges.