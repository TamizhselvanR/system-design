# 🐦 Twitter (Microblogging) - System Design

> ℹ️ Aligned to the Hello Interview walkthrough: [System Design Interview Walkthrough: Design Twitter](https://www.youtube.com/watch?v=Nfa-uUHuFHg) (video, ~23 min). Scope, technology choices and the order of the design follow the video, built from its auto-generated transcript. The video's diagram is not stored in this repo, so the flowchart in section 5 is rebuilt from the components described in the narration.
> 💡 Blocks marked **Note (my addition)** are ideas not in the video (numbers, API paths and extra deep dives); everything else mirrors it. The video itself says it is a theoretical exploration and does not describe Twitter's real internals.

## TL;DR

- **What:** Users post, edit and delete tweets, follow others, see a home timeline of tweets from people they follow, like / reply / retweet, and search tweets, at hundreds of millions of DAU.
- **Components:** Clients → L7 load balancer (round robin) → API Gateway fleet → five services (Tweet CRUD, Reply CRUD, Search, Timeline, Profile + Auth); document DB (MongoDB-style) for tweets and replies, S3 for media, Redis/Memcached cache + CDN on the read path, Elasticsearch fed by CDC, a message queue + fan-out workers for timelines, SQL for profiles, a graph DB for followers.
- **Hard problem 1, fast reads of tweets:** a cache of popular tweets plus a CDN for media and hot tweets; replies stored separately and fetched with the tweet.
- **Hard problem 2, the home timeline:** **fan-out on write** (queue → workers prepend each new tweet into every follower's timeline cache), with a **hybrid** for mega-influencers (fan-out on read, merged at request time).
- **Hard problem 3, search and abuse:** Elasticsearch reverse indexes updated through CDC; rate limiters on the write paths and IP rate limiting at the gateway.

## Table of Contents

1. [Requirements & Scope](#1-requirements--scope)
2. [Capacity & Scale Estimations](#2-capacity--scale-estimations)
3. [Core Entities & Data Model](#3-core-entities--data-model)
4. [API Design](#4-api-design)
5. [Architecture & Diagrams](#5-architecture--diagrams)
6. [Core Flows](#6-core-flows)
7. [Deep Dives, Fault Tolerance & Scale](#7-deep-dives-fault-tolerance--scale)
8. [Trade-off Matrix](#8-trade-off-matrix)

---

## 1. Requirements & Scope

### Functional (core)
- Users can **create an account and log in**.
- Users can **create, edit and delete tweets**.
- Users can **follow** other users.
- Users can view a **home timeline** of tweets from the people they follow.
- Users can **like, reply to and retweet** tweets.
- Users can **search** for tweets.

### Non-Functional
- Scale to **hundreds of millions of daily active users**, with a high volume of tweets created and read.
- **Highly available:** 99.99% uptime.
- **Security and privacy** of user data.
- **Very low latency:** users shouldn't wait long for tweets to load.

### Out of Scope
- DMs, integrity / safety systems, ad networks, and the long tail of real Twitter features (the video: "they had 17 years to build it and we have 45 minutes").
- **No recommendation system:** the timeline is simply posts from people you follow.

> 💡 **Interview tip from the video:** spend **no more than five minutes** on requirements, agree the scope with the interviewer, then move on to the design.

---

## 2. Capacity & Scale Estimations

> 💡 **Note (my addition):** the video states scale qualitatively ("hundreds of millions of DAU") and gives no numbers. These are rough working figures you can adjust.

| Metric | Assumption / calculation | Result |
| :--- | :--- | :--- |
| DAU | | **300M** |
| Tweets/day | ~100M (a fraction of users post) | **~1,200/s avg**, ~3.5K/s peak (×3) |
| Timeline loads/day | 300M × ~10 | **3B/day ≈ 35K/s avg**, ~100K/s peak |
| Read : write | | **~30 : 1** (reads dominate, as the video says) |
| Fan-out cache writes | 100M tweets × ~200 followers (mean) | **~20B inserts/day ≈ 230K/s** (why fan-out workers are async and queue-buffered) |
| Tweet storage | ~1 KB text/metadata per tweet | **~100 GB/day ≈ 36 TB/year**; media (images/video) goes to S3 and dominates storage |
| Timeline cache | 300M users × ~800 tweet IDs × 8 B | **~2 TB** of IDs (tweet bodies come from the tweet cache) |

---

## 3. Core Entities & Data Model

**Entities:** User, Tweet, Reply, Follow (social graph), Timeline, Media.

### 3.1 Tweet (document store, MongoDB-style)
Chosen because it handles rapid, frequent reads and writes and tweets need **no complex joins**: reading a tweet is "return that document". The video notes real Twitter uses an internal NoSQL store called **Manhattan** and uses an open-source equivalent here.
```json
{
  "tweet_id": "1790...",
  "user_id": "u_42",
  "content": "hello world",
  "created_at": "2026-11-03T08:00:00Z",
  "hashtags": ["hello"], "mentions": ["u_7"], "location": "...",
  "media": ["s3://bucket/key.jpg"],
  "retweets": 12, "likes": 340
}
```

### 3.2 Reply (separate document store)
Same shape as a tweet, plus a **`tweet_id` field with an index on it**, so a tweet's replies can be fetched quickly.
```json
{ "reply_id": "r_1", "tweet_id": "1790...", "user_id": "u_9", "content": "...", "created_at": "..." }
```

### 3.3 Other stores
| Data | Store | Why |
| :--- | :--- | :--- |
| **Media** (images, video) | **Object store (Amazon S3)** | Built for vast unstructured data; fast retrieval at any scale. The tweet holds a reference, not the bytes |
| **User profiles** (username, email, bio) | **SQL** | Structured attributes, ACID, joins and aggregations for analytics |
| **Follower connections** | **Graph database** | Made for networks and social ties; also useful later for recommendations, follow suggestions, integrity |
| **Timeline** | **Per-user timeline cache** (Redis / Memcached) | Most recent tweets from followed accounts, ready to read |
| **Search index** | **Elasticsearch** | Reverse indexes on tweet content, username and hashtag |
| **Popular tweets** | **Cache** (Redis / Memcached) + **CDN** | Serve hot reads without hitting the DB |

---

## 4. API Design

> 💡 **Note (my addition):** the video names services but no endpoints; these paths are inferred from the functional requirements. The server derives the user id from the session/JWT.

- `POST /tweets` — body `{ content, media[] }` → `201` `{ tweetId }` (rate-limited).
- `PATCH /tweets/{id}` · `DELETE /tweets/{id}` — edit / delete own tweet.
- `GET /tweets/{id}` → tweet plus the first page of replies.
- `POST /tweets/{id}/like` · `POST /tweets/{id}/retweet`.
- `POST /tweets/{id}/replies` — body `{ content }` (rate-limited); `GET /tweets/{id}/replies?cursor=` for more.
- `GET /timeline?cursor=&limit=20` → `{ tweets: [...], nextCursor }`.
- `GET /search?q=&cursor=` → tweets / profiles / hashtags.
- `POST /users/{id}/follow` · `DELETE /users/{id}/follow`.
- `POST /auth/signup` · `POST /auth/login` (handled by the Auth service).

---

## 5. Architecture & Diagrams

> No image from the source is in the repo; the flowchart is rebuilt from the components in the video narration: clients → load balancer → API gateway → services, with a rate limiter on the write paths, a cache and a CDN on the read path, a separate reply store, Elasticsearch via CDC, fan-out workers behind a queue, SQL + graph DB behind the profile service, and a separate auth service.

```mermaid
flowchart LR
    C["Clients<br/>web, iOS, Android"] --> LB["L7 Load Balancer<br/>round robin"]
    LB --> GW["API Gateway fleet<br/>IP rate limiting"]

    GW --> TS[Tweet CRUD Service]
    GW --> RS[Reply CRUD Service]
    GW --> SS[Search Service]
    GW --> TLS[Timeline Service]
    GW --> PS[Profile Service]

    RL1["Rate limiter<br/>(write path)"] --- TS
    TS --> S3[("Object store S3<br/>media")]
    TS --> TDB[("Tweet document DB<br/>MongoDB-style")]
    TS --> TC[("Cache: popular tweets<br/>Redis / Memcached")]
    CDN["CDN<br/>media + hot tweets"] --> C

    RS --> RDB[("Reply document DB<br/>index on tweet_id")]
    RS --> RC[("Reply cache")]

    TDB -. "CDC" .-> ES[("Elasticsearch<br/>content, username, hashtag")]
    SS --> ES

    TS -- "new tweet" --> Q[["Message queue"]]
    Q --> FW["Fan-out workers"]
    FW -- "followers of author" --> G[("Graph DB<br/>followers")]
    FW -- "prepend tweet" --> TLC[("Timeline cache<br/>per user")]
    TLS --> TLC
    TLS -- "mega-influencers:<br/>fan-out on read" --> TC

    PS --> SQL[("SQL: user profiles")]
    PS --> G
    PS --> AUTH["Auth Service"]

    GW -. "logs" .-> ELK[("ELK stack")]
    GW -. "metrics" .-> PROM["Prometheus + Grafana"]
```

Gateway and LB background: [load balancing & gateways](../fundamentals/load-balancing-gateways.md). Caching: [caching](../fundamentals/caching.md). Queues: [message queues](../fundamentals/message-queues.md).

---

## 6. Core Flows

### Flow 1: Create or edit a tweet (write path)
1. Client sends the write request to the **load balancer**, then the **API Gateway**, which forwards it to the **Tweet CRUD service**.
2. A **rate limiter** on the write path caps how many tweets one user can create in a time window (stops bot floods).
3. Tweet CRUD uploads any **media to S3**, then creates the **tweet document** (with media references) in the document DB.
4. Edits and deletes follow the same path and update the document.
5. The new tweet is placed on the **message queue** for timeline fan-out (Flow 5) and flows to Elasticsearch via **CDC**.

### Flow 2: Read a tweet (read path)
1. Request reaches the Tweet CRUD service through the gateway.
2. It checks the **cache of popular tweets** (Redis / Memcached); on a miss it reads the document DB.
3. Media is served from a **CDN** close to the user (the CDN can also serve frequently accessed tweets).
4. Likes and retweets are updates to the existing tweet and are handled in the same service.

### Flow 3: Reply
1. Reply requests go to the separate **Reply CRUD service**, through a **rate limiter**, into the **reply document store**.
2. When a tweet is opened, the app **bundles in its replies**: the reply DB is **indexed by `tweet_id`**, so the first page (a dozen to ~50) is fetched and cached with the tweet; the rest load as the user scrolls.

### Flow 4: Search
1. Request goes to the **Search service**, which queries **Elasticsearch** (reverse indexes on tweet content, username and hashtag).
2. Elasticsearch stays current from the tweet DB through **change data capture (CDC)**: every tweet change is propagated automatically.

### Flow 5: Home timeline
**Publish (fan-out on write):**
1. A new tweet goes on a **message queue** (a buffer, so bursts don't overwhelm downstream work).
2. **Fan-out workers** pull tweets off the queue one by one.
3. For each tweet a worker fetches the author's **followers** (graph DB) and **prepends the tweet to each follower's timeline cache**.

**Read:** the timeline service returns the follower's already-built timeline cache. Reads are fast because the data is prepared in advance.

**Mega-influencers (hybrid):** for accounts with millions of followers the write fan-out would overwhelm the system, so their tweets are **not** pushed. When a follower loads their timeline, the system fetches the latest tweets from the mega account and merges them into the cached timeline (fan-out on read).

### Flow 6: Profile, follow, auth
1. **Profile service:** user data in **SQL**; follow relationships in the **graph DB**.
2. A **separate Auth service** (used by the profile service) handles authentication and authorization, isolated for tighter security and so it can later integrate with other or third-party systems.

---

## 7. Deep Dives, Fault Tolerance & Scale

### 7.1 Load balancer and gateway choices
- **Routing algorithm:** round robin (rotates evenly), least connections, or IP hash (same client, same server). The video picks **round robin**: simple and fair, and the backend servers are **stateless**, so no sticky connections are needed.
- **Layer:** the video picks a **layer 7** load balancer, so it can route on URL or headers, support feature rollouts and more complex traffic management. (Layer 4 is faster but sees only IP and port.)
- **API gateway fleet** forwards each request to the right microservice. Client + load balancer + API gateway appear in roughly 90% of system design interviews.

### 7.2 Why a separate Reply service and store
- **Scalability:** popular tweets can collect thousands of replies; storing them inside the tweet makes the document huge, and separate storage lets replies scale independently (critical for viral tweets).
- **Performance:** a tweet can be fetched without loading all its replies.
- Storing replies in the tweet is "not a terrible idea" for a tiny service, but separate wins here.

### 7.3 Timeline: fan-out on read vs on write vs hybrid

> 🔗 For a deeper dive on just the feed (DynamoDB-stored precomputed feeds, chunked SQS fan-out, replicated post cache, cursor paging) see [News feed](news-feed.md). This design keeps the timeline in a cache and spends its time on the whole product.
| Approach | How | Verdict |
| :--- | :--- | :--- |
| **Fan-out on read** | On each request, query who you follow, fetch all their tweets, sort by time | Slow and expensive; fails the low-latency requirement |
| **Fan-out on write** | Queue + workers prepend each new tweet into every follower's timeline cache | Reads are lightning fast; writes are heavier. Matches the read-heavy, low-latency goals |
| **Hybrid (chosen)** | Fan-out on write for normal users; fan-out on read for mega-influencers | Avoids millions of cache updates for one tweet |

### 7.4 Search
A simple scan of the tweet DB is too slow. Use **Elasticsearch** with reverse indexes on tweet content, username and hashtag, kept in sync by **CDC**. "If you need full-text search, Elasticsearch is likely a strong bet." See [Elasticsearch](../databases/elasticsearch.md).

### 7.5 Profile data: SQL and a graph database
- **SQL** for users: structured attributes, efficient queries, ACID integrity, joins and aggregations for analytics.
- **Graph DB** for followers: built for social networks; the graph also feeds recommendation, follow suggestions and integrity systems later.

### 7.6 Security
1. **Authentication and authorization:** every request is from a legitimate user with the right permissions, handled by the Auth service.
2. **Encryption:** HTTPS in transit; encryption at rest, which most modern databases support natively ("often just flipping a switch").
3. **Rate limiting:** per-user limiters on tweet and reply creation, plus **IP rate limiting at the API gateway** to blunt DDoS and bots.
4. **Input validation and sanitisation** on client and server, against SQL injection and cross-site scripting.

### 7.7 Monitoring and testing
- **Health checks:** Prometheus collects metrics and Grafana dashboards them; know at once if the tweet or profile service goes down.
- **Logging:** log every action (post, login) to an **ELK stack** (Elasticsearch stores, Logstash processes, Kibana visualises); all services, the gateway and the databases send logs.
- **Real-time alerts:** traffic surges or repeated failed logins trigger Alertmanager / PagerDuty notifications (email, Slack).
- **Load testing** before new features to find bottlenecks.
- **Automated testing in CI** (Jenkins / GitHub Actions): unit tests plus integration tests, important in a microservice design.
- **Backups and recovery:** regular backups, and **periodically test restores**.

### 7.8 Extra deep dives
> 💡 **Note (my addition, on par):** points the video doesn't cover but interviews often probe.
> - **Timeline cache is capped:** keep a bounded list of tweet IDs per user (the classic figure is about **800**), trim on every prepend, and store IDs, not bodies. Hydrate tweet bodies in a batch from the tweet cache. Past the cap, end the feed or fall back to a bounded fan-out on read.
> - **Cursor pagination:** the client sends the ID of the last tweet it saw; time-sortable IDs (Snowflake-style) make "older than this ID" a cheap range query and avoid `OFFSET`.
> - **Cold timelines:** inactive users' caches are evicted; rebuild on demand with fan-out on read, then cache.
> - **Celebrity read hot key:** millions reading one account's tweets is a **read** hot spot, not a write one. Cache first (Redis / CDN); only then consider read replicas of the key. See [hot keys in the use-cases doc](../use-cases.md#hot-keys-the-celebrity-timeline) and [DynamoDB hot partitions](../databases/dynamodb.md).
> - **Deletes and edits:** write a tombstone and invalidate the tweet cache; timeline entries are IDs, so a deleted ID is filtered out at hydration.
> - **Retweets and likes counters:** update asynchronously or in sharded counters; exact real-time counts aren't required.
> - **Idempotent creates:** accept an `Idempotency-Key` on `POST /tweets` so a retried request doesn't post twice.
> - **Media uploads:** use pre-signed S3 URLs so large files don't flow through the tweet service.
> - **Hybrid threshold:** the "mega-influencer" cutoff (follower count) is a tunable, not a constant.

### 7.9 Failure summary
| Failure | Behaviour |
| :--- | :--- |
| A tweet burst | The queue buffers it; fan-out workers drain it at a steady rate. |
| Fan-out worker crashes | The message stays on the queue (not acknowledged) and another worker takes it; cache prepends must be idempotent (skip if the tweet ID is already present). |
| Timeline cache lost | Rebuild on demand by fan-out on read, then repopulate. |
| Tweet cache miss storm | Reads fall through to the document DB; popular tweets re-warm the cache; CDN absorbs media. |
| Elasticsearch lags | Search is briefly stale; tweets are still readable by ID. |
| A service goes down | Health checks and alerts fire; the gateway stops routing to it; other services keep working (microservices isolate failures). |
| Bot flood on writes | Per-user rate limiters and IP rate limiting at the gateway reject excess requests. |

---

## 8. Trade-off Matrix

| Decision | Chosen | Alternatives | Why alternatives lose |
| :--- | :--- | :--- | :--- |
| Load balancing | **L7, round robin** | L4; least connections; IP hash | Stateless servers need no stickiness; L7 allows content-based routing and rollouts. |
| Tweet storage | **Document DB (MongoDB-style)** | SQL | Fast frequent reads/writes and no joins; real Twitter uses its own NoSQL store (Manhattan). |
| Media | **S3 object storage + CDN** | Store in the DB | Blob stores are built for unstructured data and fast retrieval at any scale. |
| Replies | **Separate store, indexed by `tweet_id`** | Embedded in the tweet | Viral tweets would bloat the document; separate allows independent scaling and cheaper tweet reads. |
| Search | **Elasticsearch + CDC** | Scan the tweet DB | Reverse indexes give low-latency full-text search; CDC keeps them current. |
| Timeline | **Fan-out on write + hybrid for mega accounts** | Pure fan-out on read; pure fan-out on write | Pure read is too slow; pure write can't survive celebrity tweets. |
| User data | **SQL** | NoSQL | Structured attributes, ACID, joins and analytics. |
| Social graph | **Graph DB** | Join table in SQL | Built for network traversal; enables recommendation and integrity features later. |
| Auth | **Separate Auth service** | Inside the profile service | Isolation gives tighter security, focus, and flexibility to integrate other systems. |
| Abuse control | **Per-user limiters on writes + IP limiting at the gateway** | None / client-side only | Stops bots and DDoS from degrading the service. |
| Observability | **Prometheus + Grafana, ELK, Alertmanager / PagerDuty** | Ad hoc logs | Health, searchable logs and alerts catch outages and attacks fast. |
