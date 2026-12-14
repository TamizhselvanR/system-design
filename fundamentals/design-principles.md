# 🧭 Design Principles Cheat Sheet

## TL;DR

| Principle | One-liner |
| --- | --- |
| **Requirements first** | Clarify functional + non-functional needs before drawing boxes |
| **Everything is a trade-off** | Name what you give up (consistency, cost, latency, complexity) |
| **Design for failure** | Assume every network call, disk and node will fail |
| **Scale horizontally, stay stateless** | Push state into stores so any instance can serve any request |
| **Keep it simple** | Start with the simplest design that meets the numbers; add parts when a number forces you |
| **Idempotent by default** | Retries are inevitable; make them safe |
| **Decouple with async** | Queues absorb spikes and isolate failures |
| **Read/write asymmetry** | Optimize the hot path; most systems are 10-1000x read-heavy |
| **Partition by access pattern** | Pick shard keys from queries, not from the schema |
| **Observe everything** | If you can't measure it, you can't operate it |
| **Secure by design** | Least privilege, validate at the edge, encrypt in transit and at rest |

When stuck in an interview: **requirements → numbers → simplest design → find the bottleneck → fix it → state the trade-off.**

## Contents
1. [Requirements drive design](#1-requirements-drive-design)
2. [Trade-offs, not best practices](#2-trade-offs-not-best-practices)
3. [Simplicity and evolution](#3-simplicity-and-evolution)
4. [Scalability](#4-scalability)
5. [Availability and failure](#5-availability-and-failure)
6. [Consistency and data](#6-consistency-and-data)
7. [Loose coupling and async](#7-loose-coupling-and-async)
8. [Performance](#8-performance)
9. [Operability and security](#9-operability-and-security)
10. [Principles in code (SOLID, DRY, KISS)](#10-principles-in-code-solid-dry-kiss)
11. [Interview Gotchas](#interview-gotchas)
12. [Related](#related)

## 1. Requirements drive design

| Rule | Detail |
| --- | --- |
| Split the requirements | Functional (what it does) vs non-functional (scale, latency, availability, consistency, durability, cost) |
| Quantify | "Fast" is not a requirement; "p99 < 200 ms at 50k QPS" is |
| Scope out loud | State what you are *not* building |
| Let numbers pick the design | Estimates decide whether you need sharding, a cache or a queue at all |

## 2. Trade-offs, not best practices

| Tension | Choosing one side costs you the other |
| --- | --- |
| Consistency vs availability (CAP) | During a partition you pick one; otherwise it's latency vs consistency (PACELC) |
| Latency vs throughput | Batching raises throughput and per-item latency |
| Latency vs cost | Caches, replicas and over-provisioning buy speed with money |
| Read cost vs write cost | Indexes, denormalization and fan-out-on-write speed reads, slow writes |
| Simplicity vs flexibility | Every abstraction layer is more to operate and debug |
| Durability vs write speed | `fsync` per write vs batched or async replication |

Say it as: **"I choose X because requirement Y matters most, and I accept Z."**

## 3. Simplicity and evolution

| Principle | Meaning |
| --- | --- |
| KISS | Prefer boring, proven tech; a single Postgres goes a long way |
| YAGNI | Don't build for 100x scale on day one; design so you *can* grow (stateless services, sensible shard key) |
| Monolith first | Split into services along team and scaling boundaries, not for fashion |
| Reversible decisions are cheap | Spend design time on the hard-to-change ones: data model, public API, shard key |
| Evolve, don't rewrite | Migrate incrementally (expand/contract, strangler pattern) |

## 4. Scalability

| Principle | Detail |
| --- | --- |
| Scale out over up | Vertical scaling is simple but capped and a single point of failure |
| Stateless services | Session and state in Redis/DB/token so any node can handle any request |
| Shared-nothing | Partition data so shards do not coordinate on the hot path |
| Avoid hot spots | A skewed key (celebrity user, hot product) defeats sharding; use salting or caching |
| Find the bottleneck | Usually the database first, then the network, then CPU |
| Scale each tier independently | Reads, writes, and background work have different curves |

## 5. Availability and failure

| Principle | Detail |
| --- | --- |
| No single point of failure | Redundancy at every tier, across zones |
| Assume failure | Timeouts, retries with jitter, circuit breakers, bulkheads |
| Fail fast, degrade gracefully | Serve stale or partial data rather than an error page |
| Contain the blast radius | Cells, bulkheads, per-tenant limits, staged rollouts |
| Plan recovery | Define RPO and RTO; test restores and failover, not just backups |
| Availability multiplies | Serial dependencies: 99.9% x 99.9% is about 99.8%. Minimize the critical path |

See [Resilience patterns](resilience-patterns.md).

## 6. Consistency and data

| Principle | Detail |
| --- | --- |
| Single source of truth | One system owns each piece of data; everything else is a derived copy |
| Pick consistency per feature | Payments and inventory: strong. Feeds and counters: eventual is fine |
| Idempotency by default | Idempotency keys on writes; at-least-once delivery + idempotent consumers |
| Avoid distributed transactions | Prefer sagas, outbox and compensation over 2PC |
| Model for the queries | Access patterns drive schema, indexes and shard key |
| Immutable where possible | Append-only logs and events make audit, replay and debugging easier |

See [Replication & consistency](replication-consistency.md) and [Idempotency & distributed transactions](idempotency-distributed-transactions.md).

## 7. Loose coupling and async

| Principle | Detail |
| --- | --- |
| Queue the slow stuff | Emails, thumbnails, analytics: return fast, process later |
| Buffer spikes | A queue turns a traffic burst into steady consumer load |
| Backpressure and bounds | Bounded queues; reject or shed rather than grow forever |
| Explicit contracts | Versioned APIs and schemas; additive changes only |
| Own your data | No service reads another service's database |
| Dead-letter queues | Poison messages must not block the stream |

## 8. Performance

| Principle | Detail |
| --- | --- |
| Do less work | The fastest request is one you never make: cache, CDN, batch |
| Move data closer | CDN, regional replicas, edge compute |
| Optimize the hot path | Measure, find the 20% of code serving 80% of traffic |
| Watch the tail | p99 matters more than average at scale; fan-out amplifies it |
| Precompute vs compute on read | Precompute when reads dominate and staleness is acceptable |
| Cache with a plan | Know the invalidation, TTL and stampede strategy before adding it |

## 9. Operability and security

| Principle | Detail |
| --- | --- |
| Observability built in | Metrics, structured logs, traces with correlation IDs; alert on SLOs |
| Automate deploys | CI/CD, canaries, feature flags, one-click rollback |
| Least privilege | Narrow IAM roles, scoped tokens, no shared credentials |
| Defence in depth | Validate at the edge and again in services; never trust the client |
| Encrypt | TLS in transit, encryption at rest, secrets in a vault |
| Design for deletion | Retention policies, PII handling and right-to-erasure from the start |

## 10. Principles in code (SOLID, DRY, KISS)

| Principle | Short form |
| --- | --- |
| **S**ingle responsibility | One reason to change per class/module |
| **O**pen/closed | Extend behavior without editing existing code |
| **L**iskov substitution | Subtypes must work wherever the base type is expected |
| **I**nterface segregation | Many small interfaces beat one fat one |
| **D**ependency inversion | Depend on abstractions; inject dependencies (see [FastAPI DI](../languages/fastapi/03-dependency-injection.md)) |
| DRY | One representation of each piece of knowledge (don't over-abstract on a coincidence) |
| Law of Demeter | Talk to direct collaborators only |
| Composition over inheritance | Assemble behavior rather than deep hierarchies |

## Interview Gotchas

- **"Which database/cache/queue?"** Answer with the access pattern and numbers, not a brand name.
- **Over-engineering is a failure mode.** Adding Kafka, sharding and microservices for 100 QPS signals poor judgement.
- **Never present a design without its downside.** Every choice gets a "what we give up".
- **"What if this component dies?"** Have the answer ready for every box on your diagram.
- **"How would this evolve at 10x?"** Name the first bottleneck and the next step, not a rewrite.
- **Consistency is per use case**, not a global setting.
- **Don't skip non-functional requirements.** They, not the features, decide the architecture.

## Related

- [Interview framework checklist](../quick-reference/interview-framework-checklist.md)
- [Choosing DB, cache, queue](../quick-reference/choosing-db-cache-queue.md)
- [Resilience patterns](resilience-patterns.md)
- [Replication & consistency](replication-consistency.md)
- [Idempotency & distributed transactions](idempotency-distributed-transactions.md)
- [Sharding & partitioning](sharding-partitioning.md)
- [Observability](observability.md)
