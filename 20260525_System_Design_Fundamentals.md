type: Atomic_Note
tags: [system-design, interview-prep, architecture, scalability, fault-tolerance]
links: ["[[20260316_Distributed_Systems_and_Architecture]]", "[[20260525_Scalability_Patterns]]", "[[Index_System_Design]]"]

# System Design Fundamentals — The Interviewer's Framework

> Context: What is system design, how do FAANG interviewers evaluate it, and what is the universal framework for approaching any design problem?

From the perspective of a **FAANG system design interviewer**, system design is not about memorizing specific architectures. It is a test of your ability to navigate trade-offs under ambiguity. The interviewer has a rubric — they are watching you decompose a vague problem ("Design Twitter") into concrete decisions about data flow, consistency, fault tolerance, and cost.

The candidates who ace this do not jump to a whiteboard and start drawing boxes. They follow a **framework** that proves they can think like an engineer building at planetary scale.

---

## 1. What Is System Design?

System design is the process of defining the architecture, components, modules, interfaces, and data flow of a system to satisfy specified requirements. It is the *how* that turns a product spec into running software.

But from an interviewer's chair, there is a more precise definition:

**System design is a structured trade-off conversation.** Every decision — SQL vs NoSQL, synchronous vs async, monolithic vs microservices — is a bet on one axis at the expense of another. The interviewer wants to see that you know what you are giving up when you choose.

---

## 2. The Interviewer's Rubric

Interviewers score candidates across four axes:

| Axis | What they watch | The trap |
|------|----------------|----------|
| **Scope** | Did you clarify requirements before designing? | Candidates who design before understanding scope build the wrong thing. |
| **Structure** | Do you have a repeatable approach (requirements → estimation → data model → high-level design → deep dives)? | Jumping to a specific technology ("Let's use Kafka!") without justifying why. |
| **Trade-offs** | Can you articulate what your design sacrifices? | Claiming your design is perfect — every design has a downside. |
| **Depth** | When asked "how would you scale X?" can you drill into three levels of detail? | Hand-waving. Saying "we'll cache it" without specifying what, where, TTL, invalidation strategy, or consistency implications. |

---

## 3. The Universal Framework (Always Use This)

Here is the exact step-by-step that maps to the interviewer's mental rubric:

### Step 1: Clarify Requirements (Scope)
Do not write code yet. Ask questions:

| Type | Questions |
|------|-----------|
| **Functional** | What features does the system need? (Post tweets, view timeline, follow users) |
| **Non-functional** | How many users? (DAU/MAU), How much traffic? (read/write ratio), Latency targets? (P99 < 200ms), Durability? (can we lose data?) |

**Interview tip**: If you don't clarify non-functional requirements, your design is unfalsifiable — and the interviewer cannot give you full credit.

### Step 2: Estimation (Back-of-Envelope)
Quantify the problem so your design choices have a basis:

- **Daily active users**: 100M MAU, 50M DAU
- **Writes**: Each user posts 0.5 tweets/day → 25M writes/day → ~300 writes/sec (peak 2x = 600)
- **Reads**: Timeline reads are 10x more frequent than writes → 3000 reads/sec peak
- **Storage**: Each tweet ~1KB → 25M × 1KB = 25GB/day → ~9TB/year
- **Bandwidth**: 300 writes/sec × 1KB = 300KB/s upload; 3000 reads/sec × ~50 tweets per read × 1KB = 150MB/s download

**Why interviewers care**: Estimation proves you can reason about scale. A design for 1000 users is different from a design for 100 million. If you design for 100 million without estimating, you will over-engineer.

### Step 3: Data Model (The Schema)
Design the data model first. It constrains the rest of the architecture.

```sql
-- Core entities for Twitter-like system
Users: user_id (PK), name, email, created_at
Tweets: tweet_id (PK), user_id (FK), content, created_at
Follows: user_id (FK), follows_user_id (FK)  -- composite PK
Timeline: user_id (FK), tweet_id (FK), authored_by, timestamp  -- denormalized
```

**Interview tip**: Your data model reveals how you think about relationships. Start here before APIs or services.

### Step 4: High-Level Design (The Boxes)
Draw the 3-5 major components and the data flow between them:

```
Client → CDN → Load Balancer → API Gateway → Write Path (Tweet Service → DB)
                                              → Read Path (Timeline Service → Cache → DB)
```

At this layer, you are proving you know the shape of the system. Don't dive deep yet — the interviewer will ask you to.

### Step 5: Deep Dive on Bottlenecks (The Trade-offs)
The interviewer will pick a component and say: "This part — go deeper." This is where the score separates.

Common deep-dive topics:
- **Database**: Sharding strategy? Read replicas? Indexing?
- **Caching**: What layer? What TTL? Invalidation strategy? Cache-aside vs write-through?
- **Consistency**: Strong vs eventual? How do you handle conflicts?
- **Failure**: What happens when this service dies? What's the backup?

---

## 4. The Three Non-Functional Pillars Every Design Must Address

Interviewers evaluate your design against these three pillars. Miss one, and the design is incomplete.

| Pillar | The question |
|--------|-------------|
| **Scalability** | Can this handle 10x the traffic without rewriting everything? |
| **Fault Tolerance** | What breaks when a service, a machine, or a whole region goes down? |
| **Performance** | Is the system fast enough at P99 for the stated requirements? |

---

## 5. Common Interview Mistakes

| Mistake | Why it sinks you |
|---------|-----------------|
| **Single solution focus** | Proposing Kafka immediately without considering queue alternatives. The interviewer thinks you have one tool and see everything as a nail. |
| **Ignoring the database** | Drawing load balancers and services for 30 minutes then saying "and we'll put it in a database." The database is usually the bottleneck. Spend time on it. |
| **No failure mode analysis** | Never asking "what if this component dies?" A design that assumes everything runs perfectly is not a design — it's a wish. |
| **One-size-fits-all** | Proposing microservices for a system with 1000 users. The correct answer for small scale is often a monolith. |
| **Silence** | Staring at the whiteboard without narrating your thought process. The interviewer cannot give partial credit to a blank board. |

---

## 6. The One-Sentence Takeaway

*"System design interviews test your ability to navigate ambiguity and trade-offs — not your knowledge of specific technologies. Always clarify scope, quantify the problem, model the data, sketch the high-level flow, and then defend your choices by naming what you sacrificed for each one."*
