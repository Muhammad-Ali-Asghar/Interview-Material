type: Structure_Note
tags: [system-design, index, architecture, interview-prep]
links: ["[[20260525_System_Design_Fundamentals]]", "[[20260525_Scalability_Patterns]]", "[[20260525_Fault_Tolerance_Patterns]]", "[[20260525_System_Design_Patterns_Catalog]]", "[[Index_Interview_Prep]]"]

# Index — System Design

> Entry point for all system design notes in this knowledge base.

## The Core Framework

| Note | What it answers |
|------|----------------|
| [[20260525_System_Design_Fundamentals]] | What is system design? The interviewer's rubric, the 5-step framework, estimation, requirements gathering. |

## Scalability

| Note | What it answers |
|------|----------------|
| [[20260525_Scalability_Patterns]] | How do you handle 10x traffic? Vertical vs horizontal scaling, database sharding, read replicas, caching patterns, load balancing, async processing, CDN. |

## Fault Tolerance & Reliability

| Note | What it answers |
|------|----------------|
| [[20260525_Fault_Tolerance_Patterns]] | How do you survive failures? Circuit breaker, bulkhead, timeout, retry with backoff, graceful degradation, chaos engineering, health checks. |

## Architecture Patterns

| Note | What it answers |
|------|----------------|
| [[20260525_System_Design_Patterns_Catalog]] | What are the common architectural patterns? CQRS, Event Sourcing, Saga, Strangler Fig, Throttling, Materialized Views, Queue-Based Load Leveling. |

## Related Existing Notes

- [[20260316_Distributed_Systems_and_Architecture]] — High-density answers on concurrency, distributed systems, SOA, microservices.
- [[20260316_Caching_Strategies_Redis_Memcached_HTTP]] — HTTP caching, Redis vs Memcached, cache invalidation.
- [[20260316_Sharding_vs_Partitioning]] — Database partitioning (vertical/horizontal) vs distributed sharding.
- [[20260316_SOA_and_Serverless_Architecture]] — Evolution from enterprise SOA to serverless/FaaS.
- [[20260316_Service_Mesh_Architecture]] — Sidecar pattern, data plane, control plane.
- [[20260316_Ambient_Mesh_and_eBPF]] — Sidecar vs eBPF/Ambient Mesh trade-offs.
- [[20260316_Nginx_Architecture]] — Event-driven reverse proxy architecture.
- [[20260316_Envoy_Traefik_vs_Nginx]] — Cloud-native proxy comparison.
- [[20260316_WebSockets_Architecture]] — Stateful persistent connection trade-offs.
