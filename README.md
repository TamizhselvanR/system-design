# 📚 System Design & Engineering Cheat Sheet

A structured interview and engineering reference covering system-design fundamentals, database selection, high-level architectures, language internals, and DevOps tooling.

> **Contributions are warmly welcome!** Whether you want to fix a typo, add a missing diagram, or write a new system design, jump to [Contributing](#-contributing) below.

## How to use it

- **Every topic starts with a `TL;DR`** (5–8 lines) for fast interview-day review; scroll down for deep dives, examples, and trade-offs.
- **Long topics are split into parts.** Index pages (like [`languages/javascript.md`](languages/javascript.md)) give a quick overview and topic finder, with each part in a sibling folder.
- **Interview day?** Start with [`quick-reference/`](quick-reference/README.md), then skim the fundamentals you're weakest on.
- Each file ends with a **Related** section linking to neighboring topics.

---

## ⚡ "I need to…" quick lookup

| I need to… | Go to |
| :--- | :--- |
| Run a 45-minute design interview | [Interview framework checklist](quick-reference/interview-framework-checklist.md) |
| Estimate QPS, storage, bandwidth | [Back-of-envelope estimation](quick-reference/back-of-envelope-estimation.md) · [Latency & scale numbers](quick-reference/latency-and-scale-numbers.md) |
| Pick a database, cache, or queue | [Choosing DB, cache, queue](quick-reference/choosing-db-cache-queue.md) · [Database selection matrix](databases/master.md) · [Product use-case matrix](use-cases.md) |
| Scale a database | [Sharding & partitioning](fundamentals/sharding-partitioning.md) · [Replication & consistency](fundamentals/replication-consistency.md) · [Consistent hashing](fundamentals/consistent-hashing.md) |
| Stop duplicate payments / retries | [Idempotency & distributed transactions](fundamentals/idempotency-distributed-transactions.md) · [Resilience patterns](fundamentals/resilience-patterns.md) |
| Design an API | [REST API design](fundamentals/api-design.md) · [Rate limiting](fundamentals/rate-limiting.md) · [Security & auth](fundamentals/security-auth.md) |
| Handle async work | [Message queues](fundamentals/message-queues.md) · [Background tasks (FastAPI)](languages/fastapi/05-background-tasks-airflow.md) · [Sidekiq & Puma (Rails)](languages/ruby-on-rails/06-sidekiq-and-puma.md) |
| Make things faster | [Caching](fundamentals/caching.md) · [CDN](fundamentals/cdn.md) · [Concurrency & tail latency](fundamentals/latency-concurrency.md) |
| Do a safe DB migration | [SQL zero-downtime migrations](databases/sql-examples/06-zero-downtime-migrations.md) · [Rails migrations](languages/ruby-on-rails/04-migrations.md) |
| Debug / monitor a system | [Observability](fundamentals/observability.md) |

---

## 🧭 Quick Reference

> Index: [`quick-reference/README.md`](quick-reference/README.md)

- [Interview Framework Checklist](quick-reference/interview-framework-checklist.md) — step order, what to say, and 45-minute time budget
- [Back-of-the-Envelope Estimation](quick-reference/back-of-envelope-estimation.md) — formulas plus worked examples
- [Latency & Scale Numbers](quick-reference/latency-and-scale-numbers.md) — disk/network numbers and availability nines
- [Choosing a Database, Cache, Queue & Consistency Model](quick-reference/choosing-db-cache-queue.md) — decision trees and "pick X when" tables

---

## 🏗️ Fundamentals

### Data, Caching & Scaling
- [Caching Architecture & Strategies](fundamentals/caching.md) — read/write strategies, eviction, stampede & avalanche
- [CDN (Content Delivery Network)](fundamentals/cdn.md) — edge caching, invalidation, pull vs. push
- [Consistent Hashing](fundamentals/consistent-hashing.md) — hash rings, virtual nodes, rebalancing
- [Sharding & Partitioning](fundamentals/sharding-partitioning.md) — partition keys, hot shards, cross-shard queries
- [Replication & Consistency](fundamentals/replication-consistency.md) — leader/follower, CAP/PACELC, consistency models

### Reliability, Messaging & Concurrency
- [Idempotency & Distributed Transactions](fundamentals/idempotency-distributed-transactions.md) — idempotency keys, sagas, transactional outbox
- [Resilience Patterns](fundamentals/resilience-patterns.md) — retries, exponential backoff, circuit breakers, bulkheads
- [Message Queues & Event Streaming](fundamentals/message-queues.md) — Kafka vs. SQS/RabbitMQ, delivery guarantees, DLQs
- [Concurrency, Processes & Tail Latency](fundamentals/latency-concurrency.md) — threads/processes, p99 latency, hedged requests

### Traffic, APIs, Networking & Security
- [Load Balancing & API Gateways](fundamentals/load-balancing-gateways.md) — L4 vs. L7, routing algorithms, gateway responsibilities
- [Rate Limiting Architecture & Algorithms](fundamentals/rate-limiting.md) — token bucket, sliding window, distributed Redis limiters
- [Production API Design & REST Architecture](fundamentals/api-design.md) — resource modeling, pagination, versioning, errors
- [Networking Fundamentals & Protocols](fundamentals/networking.md) — TLS, HTTP/2 & HTTP/3, gRPC, WebSockets, SSE
- [Security, Auth & Web Protection](fundamentals/security-auth.md) — JWT, OAuth2, CORS, CSRF, XSS

### Architecture & Operations
- [Design Principles](fundamentals/design-principles.md) — trade-offs, scalability, failure modes, consistency, SOLID
- [Observability](fundamentals/observability.md) — metrics, structured logging, distributed tracing, SLOs

---

## 🗄️ Databases & SQL

### Selection & Engines
- [Database Master Selection Matrix](databases/master.md) — how to pick SQL vs. NoSQL vs. Search vs. Time-series
- [Product Use Cases & Database Selection](use-cases.md) — real product use-case matrix
- [Relational Databases (SQL)](databases/sql.md) — ACID, indexes, vacuuming, connection pooling
- [Amazon DynamoDB](databases/dynamodb.md) — partition/sort keys, GSIs/LSIs, single-table design
- [Elasticsearch](databases/elasticsearch.md) — inverted indexes, analyzers, sharding, CDC sync

### SQL Architecture & Practical Examples (6 Parts)
> Index: [`databases/sql-examples.md`](databases/sql-examples.md)

1. [Schema Design & Constraints](databases/sql-examples/01-schema-ddl.md)
2. [Indexing & Query Plans](databases/sql-examples/02-indexing-and-query-plans.md)
3. [DML, Filtering & Pagination](databases/sql-examples/03-dml-filtering-pagination.md)
4. [Aggregations, Joins & CTEs](databases/sql-examples/04-aggregations-joins-ctes.md)
5. [Locking & Concurrency](databases/sql-examples/05-locking-concurrency.md)
6. [Zero-Downtime Migrations](databases/sql-examples/06-zero-downtime-migrations.md)

---

## 🏛️ High-Level Designs (HLDs)

> Index & concept map: [`hld/README.md`](hld/README.md) · All designs follow the 8-section Hello Interview structure.

### Commerce, Logistics & Booking
- [E-Commerce Platform (Amazon / eBay)](hld/amazon.md) — inventory reservation, idempotent checkout, Kafka order pipeline
- [Food Delivery (DoorDash / Zomato)](hld/food-delivery.md) — Redis cart & geospatial driver matching, order events
- [Quick Commerce (10-Minute Delivery)](hld/quick-commerce.md) — dark-store geofencing, atomic stock updates, event-driven picking
- [Ride Hailing (Uber / Lyft)](hld/ride-hailing.md) — high-throughput geo tracking, driver locks, durable workflows
- [Ticket Booking (Ticketmaster)](hld/ticketing.md) — seat holds with TTL, virtual waiting room, flash-sale protection

### Social, Feeds & Messaging
- [Chat System (WhatsApp)](hld/chat-system.md) — WebSockets, sharded Pub/Sub, inbox persistence & acks
- [News Feed (Facebook)](hld/news-feed.md) — fan-out on write vs. read, hybrid celebrity merging
- [Twitter (Microblogging)](hld/twitter.md) — timeline caching, reply storage, CDC-backed search

### Core Infrastructure & Fintech
- [URL Shortener (Bitly)](hld/url-shortener.md) — base62 ID generation, sub-100 ms redirects, batched analytics
- [Payment Alerting System](hld/payment-alerting.md) — hot-partition mitigation, atomic Redis Lua sliding windows

---

## 💻 Languages & Frameworks

<details open>
<summary><strong>💛 JavaScript</strong> — <a href="languages/javascript.md">Index</a> · 14 parts · <a href="languages/javascript/TODO.md">Topic TODOs</a></summary>

1. [Engine & Execution Context](languages/javascript/01-engine-and-execution.md)
2. [Hoisting, Variable Environment & `this`](languages/javascript/02-hoisting-variable-environment-this.md)
3. [Scope, TDZ & Shadowing](languages/javascript/03-scope-tdz-shadowing.md)
4. [Closures](languages/javascript/04-closures.md)
5. [Functions & First-Class Functions](languages/javascript/05-functions-first-class.md)
6. [Higher-Order Functions & map/filter/reduce](languages/javascript/06-higher-order-functions.md)
7. [Callbacks & the Event Loop](languages/javascript/07-callbacks-and-event-loop.md)
8. [Timers & Callback Hell](languages/javascript/08-timers-and-callback-hell.md)
9. [Promises: Basics & Chaining](languages/javascript/09-promises-basics.md)
10. [Promise APIs](languages/javascript/10-promise-apis.md)
11. [async / await](languages/javascript/11-async-await.md)
12. [Destructuring, Rest & Spread](languages/javascript/12-destructuring-rest-spread.md)
13. [Conditionals, Optional Chaining & Sorting](languages/javascript/13-conditionals-optional-chaining-sorting.md)
14. [DOM Events](languages/javascript/14-dom-events.md)

</details>

<details>
<summary><strong>💙 TypeScript</strong> — <a href="languages/typescript.md">Index</a> · 7 parts</summary>

1. [TypeScript Basics & Primitive Types](languages/typescript/01-types-and-primitives.md)
2. [Arrays, Tuples, Objects & Interfaces](languages/typescript/02-arrays-objects-interfaces.md)
3. [Unions, Literals & Type Narrowing](languages/typescript/03-unions-and-narrowing.md)
4. [Enums & Type Assertions](languages/typescript/04-enums-and-assertions.md)
5. [Generics & Utility Types](languages/typescript/05-generics-utility-types.md)
6. [Advanced Types & Patterns](languages/typescript/06-advanced-types.md)
7. [Practical TypeScript](languages/typescript/07-practical.md)

</details>

<details>
<summary><strong>🐍 Python</strong> — <a href="languages/python.md">Index</a> · 5 parts</summary>

1. [Data Structures & Mutability](languages/python/01-data-structures.md)
2. [Scope, GIL & Concurrency](languages/python/02-scope-gil-concurrency.md)
3. [Generators, Iterators & Collections](languages/python/03-generators-collections.md)
4. [OOP Internals](languages/python/04-oop-internals.md)
5. [Memory, Exceptions, Decorators & Context Managers](languages/python/05-memory-exceptions-decorators.md)

</details>

<details>
<summary><strong>⚡ FastAPI</strong> — <a href="languages/fastapi.md">Index</a> · 6 parts</summary>

1. [App Setup, Routing & Lifespan](languages/fastapi/01-app-routing-lifespan.md)
2. [Pydantic V2 & Testing](languages/fastapi/02-pydantic-and-testing.md)
3. [Dependency Injection](languages/fastapi/03-dependency-injection.md)
4. [Async HTTP & Database](languages/fastapi/04-async-http-and-db.md)
5. [Background Tasks & Airflow](languages/fastapi/05-background-tasks-airflow.md)
6. [Middleware & Deployment](languages/fastapi/06-middleware-and-deployment.md)

</details>

<details>
<summary><strong>💎 Ruby</strong> — <a href="languages/ruby.md">Index</a> · 3 parts</summary>

1. [Ruby Data Structures](languages/ruby/01-data-structures.md)
2. [Control Flow, Lambdas & OOP](languages/ruby/02-control-flow-lambdas-oop.md)
3. [Enumerables, Searching & Stacks/Queues](languages/ruby/03-enumerables-and-algorithms.md)

</details>

<details>
<summary><strong>🚆 Ruby on Rails</strong> — <a href="languages/ruby-on-rails.md">Index</a> · 7 parts</summary>

1. [Controllers, Errors & Routing](languages/ruby-on-rails/01-controllers-and-routing.md)
2. [ActiveRecord Queries & Performance](languages/ruby-on-rails/02-activerecord-queries.md)
3. [Validations & Callbacks](languages/ruby-on-rails/03-validations-callbacks.md)
4. [Migrations & Zero-Downtime](languages/ruby-on-rails/04-migrations.md)
5. [Associations](languages/ruby-on-rails/05-associations.md)
6. [Sidekiq & Puma](languages/ruby-on-rails/06-sidekiq-and-puma.md)
7. [Patterns: Concerns, Singleton & Retries](languages/ruby-on-rails/07-patterns-concerns-singleton-retry.md)

</details>

---

## 🛠️ Tools & CI/CD

### Docker
- [Docker Command Cheat Sheet](tools/docker-cheatsheet.md) — day-to-day commands, Dockerfile & compose templates
- [Docker Fundamentals & Multi-Stage Builds](tools/docker.md) (5 parts):
  1. [Docker Concepts & Vocabulary](tools/docker/01-concepts-and-vocabulary.md)
  2. [Multi-Stage Builds](tools/docker/02-multi-stage-builds.md)
  3. [Master Dockerfile (Line-by-Line)](tools/docker/03-dockerfile-line-by-line.md)
  4. [Docker Compose](tools/docker/04-docker-compose.md)
  5. [Layer Caching, Jenkins & CI](tools/docker/05-caching-and-ci.md)

### CI/CD
- [GitHub Actions & CI/CD Pipelines](tools/github-actions.md) — workflows, runners, caching, secrets, deployment patterns

---

## 🤖 Prompts (Content Generation)

Reusable prompts for authoring and maintaining guides in this repository:
- [Prompt 1: System Design to Markdown](prompts/1-design-to-markdown.md) — turn a walkthrough + notes into `hld/<topic>.md`
- [Prompt 2: Publish Markdown Design to Notion](prompts/2-markdown-to-notion-hld.md) — sync local HLDs and diagrams to Notion
- [Prompt 3: HLD Retrofit & New Designs](prompts/3-hld-retrofit-and-new-designs.md) — batch-update HLDs to the 8-section format
- [Prompt 4: New Cheat-Sheet Content](prompts/4-new-content.md) — add quick-reference, fundamentals, and tooling docs

---

## 🗺️ Suggested Study Order

1. [Interview framework checklist](quick-reference/interview-framework-checklist.md), [latency & scale numbers](quick-reference/latency-and-scale-numbers.md), [back-of-envelope estimation](quick-reference/back-of-envelope-estimation.md)
2. [Caching](fundamentals/caching.md) → [load balancing](fundamentals/load-balancing-gateways.md) → [message queues](fundamentals/message-queues.md) → [API design](fundamentals/api-design.md)
3. [Database selection](databases/master.md) → [sharding](fundamentals/sharding-partitioning.md) → [replication & consistency](fundamentals/replication-consistency.md)
4. [Idempotency](fundamentals/idempotency-distributed-transactions.md) → [resilience](fundamentals/resilience-patterns.md) → [observability](fundamentals/observability.md)
5. Walk through the [HLDs](hld/README.md), starting with [URL shortener](hld/url-shortener.md) and [chat system](hld/chat-system.md)

---

## 🤝 Contributing

Contributions of all sizes are welcome — from fixing a typo or broken link to adding a brand-new architecture breakdown!

### Great places to start
- **Missing HLD topics** listed in [`hld/README.md`](hld/README.md): Rate Limiter Service, Video Streaming (Netflix / YouTube), and Notification System.
- **Missing architecture diagrams**: see the `TODO: add diagram` callouts in [food-delivery.md](hld/food-delivery.md), [payment-alerting.md](hld/payment-alerting.md), and [quick-commerce.md](hld/quick-commerce.md) (add PNGs under `images/`).
- **Frontend & React notes**: check [`languages/javascript/TODO.md`](languages/javascript/TODO.md) for open JS/React topics.
- **New fundamentals, databases, or language cheat sheets**: expand existing notes with sharper examples, edge cases, or updated numbers.

### Style guidelines
- Start every topic file with a short **`TL;DR`** (5–8 lines) and end with a **Related** links section.
- For new HLDs, follow the 8-section format in [`prompts/1-design-to-markdown.md`](prompts/1-design-to-markdown.md).
- Keep links relative and add your new file to this `README.md` (and the relevant folder index, e.g. `hld/README.md`).

### How to contribute
1. **Fork** this repository and create a new branch (`git checkout -b docs/add-notification-hld`).
2. Make your changes and verify all relative Markdown links resolve.
3. **Commit** with a clear message and open a **Pull Request** describing what you added or improved.
