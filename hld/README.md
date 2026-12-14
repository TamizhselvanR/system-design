# 🏛️ High-Level Designs

← Back to the [main index](../README.md)

Ten full system designs. Every file follows the same 8-section [Hello Interview](../prompts/1-design-to-markdown.md) layout and opens with a **TL;DR** (what it is, the components, and its three hardest problems with one-line answers).

**The 8 sections:** 1 Requirements & Scope · 2 Capacity & Scale · 3 Core Entities & Data Model · 4 API Design · 5 Architecture & Diagrams · 6 Core Flows · 7 Deep Dives, Fault Tolerance & Scale · 8 Trade-off Matrix.

## Designs at a glance

| Design | Storage & infrastructure | Hardest problems (one-line answers) |
| :--- | :--- | :--- |
| [E-commerce (Amazon / eBay)](amazon.md) | Elasticsearch, Redis, DynamoDB, Cassandra, PostgreSQL, Kafka, Stripe | **Overselling** → reserve stock with Cassandra LWT. **Double charge** → `Idempotency-Key` before Stripe. **Checkout spikes** → `OrderPaid` on Kafka, async ACID commit |
| [Food delivery (DoorDash / Zomato)](food-delivery.md) | PostgreSQL, Redis (cart, locks, geo-index), Kafka | **Read-heavy browsing** → Catalog DB + cart in Redis. **Slow downstreams** → `OrderCreated` on Kafka. **Nearest driver** → Redis `GEOADD` / `GEORADIUS` |
| [Quick commerce (10-minute delivery)](quick-commerce.md) | PostgreSQL, Redis `GEOSEARCH`, Elasticsearch, Kafka | **What the user sees** → geofence to one dark store. **Last-item race** → atomic conditional `UPDATE`. **10-minute clock** → event-driven picking, pre-positioned drivers |
| [Payment alerting](payment-alerting.md) | Kafka, Redis Cluster (ZSET windows), PostgreSQL | **Hot partitions** → key by `merchant_id + transaction_id`. **Race-free sliding window** → one atomic Lua script. **At-least-once** → manual offset commit, unique ZSET members |
| [URL shortener (Bitly)](url-shortener.md) | PostgreSQL, Redis cache + counter, CDN | **Unique codes** → Redis `INCR` + base62. **Redirect < 100 ms** → PK index, cache, CDN. **100M DAU** → split read/write services, batched counters |
| [Chat system (WhatsApp)](chat-system.md) | DynamoDB, Redis Pub/Sub (sharded), WebSockets, blob storage | **Billions of connections** → Pub/Sub sharded by user ID. **No lost messages** → write to Inbox first, client acks. **Dead connections** → heartbeats + sequence numbers |
| [News feed (Facebook)](news-feed.md) | DynamoDB, SQS, replicated Redis | **Many follows** → precomputed feed (fan-out on write). **Celebrities** → hybrid, merge at read time. **Hot posts** → replicated (not sharded) cache |
| [Twitter (microblogging)](twitter.md) | Document DB (tweets, replies), S3, Redis cache + CDN, Elasticsearch + CDC, queue + fan-out workers, SQL + graph DB | **Fast tweet reads** → cache + CDN, replies in a separate store. **Home timeline** → fan-out on write, hybrid for mega accounts. **Search** → Elasticsearch fed by CDC |
| [Ride hailing (Uber)](ride-hailing.md) | Redis geo + locks, Kafka/SQS, Temporal, PostgreSQL/DynamoDB | **2M location writes/s** → in-memory geospatial store. **One driver, one ride** → Redis lock with TTL. **Bursts and crashes** → queue + durable execution |
| [Ticket booking (Ticketmaster)](ticketing.md) | PostgreSQL, Redis (seat locks, waiting room), Elasticsearch + CDC, Stripe | **No double booking** → Redis lock with 10 min TTL, DB OCC as backstop. **10M users, one event** → cache reads + virtual waiting room. **Search < 500 ms** → Elasticsearch fed by CDC |

## Study this design to learn that concept

| Concept | Where to look | Fundamentals file |
| :--- | :--- | :--- |
| Idempotent payments, reserve-then-deduct inventory | [Amazon](amazon.md) | [Idempotency](../fundamentals/idempotency-distributed-transactions.md) |
| Geospatial matching with Redis | [Food delivery](food-delivery.md) · [Quick commerce](quick-commerce.md) · [Ride hailing](ride-hailing.md) | [Choosing DB, cache, queue](../quick-reference/choosing-db-cache-queue.md) |
| Event-driven decoupling with Kafka | [Food delivery](food-delivery.md) | [Message queues](../fundamentals/message-queues.md) |
| Atomic Redis structures (Sets, Sorted Sets, Lua) | [Payment alerting](payment-alerting.md) | [Rate limiting](../fundamentals/rate-limiting.md) |
| Unique ID generation, read-heavy caching | [URL shortener](url-shortener.md) | [Caching](../fundamentals/caching.md) |
| WebSockets, delivery guarantees | [Chat system](chat-system.md) | [Networking](../fundamentals/networking.md) |
| Fan-out on write vs read, hot keys | [News feed](news-feed.md) (deep dive on the feed) · [Twitter](twitter.md) (whole product) | [Sharding](../fundamentals/sharding-partitioning.md) |
| Distributed locks, durable workflows | [Ride hailing](ride-hailing.md) | [Resilience patterns](../fundamentals/resilience-patterns.md) |
| Seat/inventory reservation with TTL, waiting room, flash sales | [Ticket booking](ticketing.md) | [Idempotency](../fundamentals/idempotency-distributed-transactions.md) · [Rate limiting](../fundamentals/rate-limiting.md) |

## Not written yet

Rate limiter service, video streaming (Netflix / YouTube) and notification system. For rate limiting in the meantime, see [rate-limiting.md](../fundamentals/rate-limiting.md).

## Adding a new design

Use [prompt 1](../prompts/1-design-to-markdown.md) (video + notes + diagram → `hld/<topic>.md`), then [prompt 2](../prompts/2-markdown-to-notion-hld.md) to publish it to Notion. Add it to the table above and to the [main index](../README.md).
