# 📱 System Design Product Use Cases & Database Selection

## TL;DR

- Quick map from classic system-design problems to database choices.
- **SQL (PostgreSQL)** for money, orders, accounts, memberships (ACID, joins, `FOR UPDATE`).
- **NoSQL (DynamoDB)** for key-value lookups, carts/sessions with TTL, catalogs, message history, trip/time-series data.
- Typical pattern is **polyglot**: SQL for the system of record, DynamoDB for high-scale access paths, plus Redis / Elasticsearch where needed.
- The table below lists each product, its components, the recommended DB and why; links to the matching HLDs are at the end.

A comprehensive reference mapping canonical system design interview problems (ByteByteGo & Hello Interview archetypes) to their optimal database choices (**SQL / PostgreSQL** vs. **NoSQL / DynamoDB**).

---

## Master Product-to-Database Mapping

| System / Product | Component / Data Entity | Recommended DB | Architectural Rationale |
| :--- | :--- | :--- | :--- |
| **URL Shortener** (TinyURL / Bitly) | Short URL $\rightarrow$ Long URL mapping | **NoSQL (DynamoDB)** | Pure key-value lookup (`PK = short_hash`). 2ms latency, horizontal auto-scaling, no relational joins. |
| **E-Commerce Platform** (Amazon / eBay) | Orders, Payments, Inventory | **SQL (PostgreSQL)** | Strict ACID transactions, foreign keys, row-level locking (`FOR UPDATE`) to prevent overselling. |
| | Shopping Cart | **NoSQL (DynamoDB)** | Key-value (`PK = user_id`), native 30-day TTL auto-cleanup for abandoned carts, zero lock contention. |
| | Product Catalog | **NoSQL (DynamoDB)** | Single-hop read (`PK = product_id`), dynamic attributes per category, scales to billions of items. |
| **Social Media Feed** (Twitter / X) | User Profiles & Follow Graph | **SQL (PostgreSQL)** | Relational table joins to query followers/following (`user_id` $\bowtie$ `follower_id`). |
| | Tweets & User Timeline | **NoSQL (DynamoDB)** | Time-series append-only (`PK = user_id`, `SK = timestamp`). Fast range scans for recent posts. Celebrity timelines are read-hot: see [Hot keys](#hot-keys-the-celebrity-timeline). |
| **Messaging & Chat** (WhatsApp / Slack) | User Accounts & Channels | **SQL (PostgreSQL)** | Relational membership, permissions, user auth. |
| | Message History | **NoSQL (DynamoDB)** | Enormous write velocity (`PK = channel_id`, `SK = message_id/timestamp`). Infinite horizontal write scale. |
| **Ride Hailing** (Uber / Lyft) | User & Driver Profiles, Billing | **SQL (PostgreSQL)** | Strict ACID compliance for payment settlements and user account records. |
| | Trip History & Receipts | **NoSQL (DynamoDB)** | High-throughput trip state storage (`PK = trip_id`, `SK = timestamp`). "My rides" needs a GSI (`PK = rider_id`, `SK = start_time`) or it becomes a `Scan`: see [ride hailing 7.8](hld/ride-hailing.md). |
| **Video Streaming** (Netflix / YouTube) | User Subscriptions & Billing | **SQL (PostgreSQL)** | Financial consistency, recurring subscription state. |
| | Watch History & Playback Progress | **NoSQL (DynamoDB)** | Frequent progress updates (`PK = user_id`, `SK = video_id`), sliding TTL for bookmarks. |
| **Ticketing & Flash Sales** (Ticketmaster) | Events, Venues, Seat Allocation | **SQL (PostgreSQL)** | Concurrency safety via `SELECT ... FOR UPDATE SKIP LOCKED` on seat rows to prevent double-booking. |
| **Cloud Storage** (Dropbox / Google Drive) | User Accounts & Billing | **SQL (PostgreSQL)** | Relational user billing, storage quotas, team permissions. |
| | File Chunk Metadata & Block Tree | **NoSQL (DynamoDB)** | Maps `file_id` $\rightarrow$ list of chunk hashes (`PK = file_id`, `SK = chunk_index`). Low latency. |
| **Payment Gateway** (Stripe / PayPal) | Financial Ledger & Transactions | **SQL (PostgreSQL)** | Double-entry bookkeeping, strict ACID, auditability, zero data loss. |
| | Idempotency Key Store | **NoSQL (DynamoDB)** | Fast pre-flight check (`PK = idempotency_key`) with native 24-hour TTL to prevent double charges. |
| **Web Crawler** (Google Crawler) | Crawl Frontier (URL Deduplication) | **NoSQL (DynamoDB)** | Fast lookup (`PK = url_hash`) to check if URL was already crawled; handles billions of records. |
| **Notification Service** | Templates & User Preferences | **SQL (PostgreSQL)** | Relational settings (email/SMS opt-ins, daily caps). |
| | Notification Feed & Logs | **NoSQL (DynamoDB)** | Fast inbox feed (`PK = user_id`, `SK = timestamp`), auto-expires after 90 days via TTL. |
| **API Rate Limiter** | Client Tiers & Configurations | **SQL (PostgreSQL)** | Relational user tier limits (Free: 100/min, Pro: 10,000/min). |
| | Sliding Window / Token Counters | **NoSQL (DynamoDB)** | Atomic conditional counters (or Redis for in-memory sub-millisecond tracking). |

---

## Hot Keys: The Celebrity Timeline

`PK = user_id` works for most users. A celebrity breaks it, but usually on **reads**, not writes: they post a few times a day (far below ~1,000 WCU) while millions read their timeline (above ~3,000 RCU per partition).

| Fix | How it helps |
| :--- | :--- |
| **Cache the hot timeline** (Redis / DAX / CDN with short TTL) | Best first move. Everyone sees the same recent tweets, so memory serves them and DynamoDB barely sees the traffic. |
| **Fan-out on read for celebrities** | Don't push a celebrity's tweets into 50M follower feeds. Merge their cached timeline into the follower's precomputed feed at read time ([hybrid fan-out](hld/news-feed.md)). |
| **Read replicas of the key** | Write each tweet to N copies (`user_id#0` ... `user_id#N-1`); readers pick one at random. Writes cost N times more, reads spread N ways. Use only for known-hot users, tracked in a small registry. |
| **Time-bucketed keys** (`user_id#2026-11`) | Bounds partition size for prolific accounts. Helps size and write heat, not read heat on the newest bucket. |

* **Avoid LSIs** on this table: a local secondary index imposes a 10 GB limit per partition key. Use a GSI for another access path.
* More on partition limits and write sharding: [DynamoDB cheat sheet](databases/dynamodb.md#5-preventing-hot-partitions).

---

## Detailed System Deep Dives in this Repository

See the [HLD index](hld/README.md) for a side-by-side comparison of all designs.

* **[Amazon / E-Commerce System Design](hld/amazon.md)**: Polyglot persistence with PostgreSQL, DynamoDB, Redis, and Elasticsearch.
* **[Food Delivery System (DoorDash / Zomato)](hld/food-delivery.md)**: Catalog browsing, geospatial driver matching via Redis, event-driven ordering via Kafka.
* **[Quick Commerce (10-Minute Delivery)](hld/quick-commerce.md)**: Dark store geofencing, sub-minute atomic inventory decrement, and warehouse routing.
* **[Payment Alerting System](hld/payment-alerting.md)**: Real-time fraud detection and alerting pipelines.
* **[URL Shortener (Bitly)](hld/url-shortener.md)**: Counter + base62 codes, cached redirects, aligned to Hello Interview.
* **[Chat System (WhatsApp)](hld/chat-system.md)**: WebSockets, sharded Redis Pub/Sub routing, DynamoDB inbox.
* **[News Feed (Facebook)](hld/news-feed.md)**: Hybrid fan-out, precomputed feeds, replicated hot-post cache.
* **[Twitter (Microblogging)](hld/twitter.md)**: Tweets and replies, Elasticsearch search via CDC, fan-out on write with a hybrid for mega-influencers, SQL profiles and a graph DB for followers.
* **[Ride Hailing (Uber)](hld/ride-hailing.md)**: Redis geospatial matching, driver locks, durable workflows.
