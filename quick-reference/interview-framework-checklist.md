# ✅ System Design Interview Framework Checklist

## TL;DR

| Step | Goal | Minutes (of 45) |
| --- | --- | --- |
| 1. Requirements | Scope: functional, non-functional, out of scope | 5 |
| 2. Core entities | Nouns of the system | 2 |
| 3. API design | Endpoints that satisfy the functional requirements | 5 |
| 4. High-level design | Boxes and arrows covering each requirement | 10-15 |
| 5. Deep dives | Scale, bottlenecks, failure, trade-offs | 10-15 |
| Wrap-up | Summarise, risks, extensions | 2-3 |

Order: **Requirements → Entities → API → High-level design → Deep dives**. Drive the conversation; don't wait to be asked.

## Contents
1. [Step by step](#step-by-step)
2. [45-minute time budget](#45-minute-time-budget)
3. [Common mistakes](#common-mistakes)
4. [Interview Gotchas](#interview-gotchas)
5. [Related](#related)

## Step by Step

| Step | What to say / do | Output on the board |
| --- | --- | --- |
| **1. Requirements** | Ask clarifying questions. Functional: "users can ...". Non-functional: scale, latency, availability vs consistency, durability. Declare out of scope. Pick the top 3 features. | Bulleted lists; one line of numbers (DAU, QPS) |
| **2. Core entities** | List nouns (User, Post, Ticket, Order). No fields yet, only relationships. | Entity list |
| **3. API design** | One endpoint per functional requirement. REST by default; state verb, path, body, response. Note pagination, auth via token, idempotency for writes. | `POST /orders`, `GET /feed?cursor=` |
| **4. High-level design** | Walk each requirement through the system: client → LB/gateway → services → DB. Choose DB with a reason. Keep it simple and working end to end first. | Diagram + data flow narrated |
| **5. Deep dives** | Address non-functional requirements: scale, hot spots, caching, sharding, consistency, failure modes, observability. Offer 2-3 topics, let the interviewer steer. | Targeted diagram changes |

### Step 1 prompts
- Who are the users and what are the core actions?
- Scale: DAU, read:write ratio, data size, peak vs average?
- Consistency vs availability: what breaks if data is stale?
- Latency target (e.g. p99 < 200 ms)? Global or single region?
- What is explicitly **out of scope** (e.g. payments, analytics, admin)?

### Step 4 template (talk track)
1. Entry: client → CDN/LB → API gateway (auth, rate limit).
2. One service per cohesive domain only if justified. A monolith is a fine start.
3. Data: pick store per access pattern ([choosing guide](choosing-db-cache-queue.md)).
4. Async work: queue/stream for slow or fan-out tasks.
5. Trace one request for each functional requirement.

### Step 5 menu (pick relevant ones)
- Scaling reads: caching, replicas, CDN.
- Scaling writes: sharding, queues, batching.
- Hot keys / celebrity problem.
- Consistency and race conditions (locks, idempotency, transactions).
- Failure handling: retries, circuit breakers, DLQ, multi-AZ.
- Observability and security.

## 45-Minute Time Budget

| Minutes | Activity |
| --- | --- |
| 0-5 | Requirements and quick estimates |
| 5-7 | Entities |
| 7-12 | API |
| 12-27 | High-level design (get a working design on the board) |
| 27-42 | Deep dives (the interviewer's chosen topics first) |
| 42-45 | Recap, trade-offs, what you would do next |

Adjust: for senior+ roles, shorten steps 1-3 (~10 min total) and give deep dives more time.

## Common Mistakes

- Jumping to the diagram before scoping requirements.
- Designing every feature; no prioritisation.
- Over-engineering: Kafka, microservices and sharding for 100 QPS.
- Not doing the math, so no justification for choices.
- Silent thinking; the interviewer can't grade what they can't hear.
- Ignoring non-functional requirements until the end.
- Never naming trade-offs ("I chose X over Y because ...").
- Leaving single points of failure unaddressed.
- Treating the first design as final instead of iterating on bottlenecks.

## Interview Gotchas

- **"What would you do first?"** Clarify requirements. One line: *"Let me scope the problem before I draw anything."*
- **"Why that database?"** Tie it to the access pattern and consistency need, and state what you give up.
- **"How does it scale 10x?"** Re-run estimates, name the first bottleneck, and give the fix (cache, shard, queue).
- **"What if this component dies?"** Redundancy, health checks, failover, graceful degradation.
- **"Is your API idempotent?"** Idempotency key on non-idempotent POSTs.
- **Interviewer silent or pushing back?** Treat it as a hint, restate their concern, adapt.
- **Running out of time:** announce what you'll cover, and cover it. A complete simple design beats a half-finished complex one.

## Related

- [Latency & scale numbers](latency-and-scale-numbers.md)
- [Back-of-envelope estimation](back-of-envelope-estimation.md)
- [Choosing DB, cache, queue](choosing-db-cache-queue.md)
- [API design](../fundamentals/api-design.md)
- [Resilience patterns](../fundamentals/resilience-patterns.md)
- [Use cases](../use-cases.md)
