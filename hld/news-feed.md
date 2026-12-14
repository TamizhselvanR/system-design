# 📰 News Feed (Facebook) - System Design

> ℹ️ Aligned to the Hello Interview breakdown: [Design Facebook News Feed](https://www.hellointerview.com/learn/system-design/problem-breakdowns/fb-news-feed). Scope, numbers and technology choices follow that page.
> 💡 Blocks marked **Note (my addition)** are ideas I judged better than or on par with the source; everything else mirrors it.
> 🔗 For the same problem seen as a whole product (tweets, replies, search, profiles, security and monitoring), see [Twitter](twitter.md); this file goes deeper on the feed itself.

## TL;DR

- **What:** Users create posts, follow other users, and read a reverse-chronological feed of the people they follow.
- **Components:** API Gateway / Load Balancer, stateless Post Service, Feed Service, DynamoDB (Post, Follow, PrecomputedFeed), SQS + feed-fan-out workers, replicated Redis post cache.
- **Hard problem 1, users who follow many accounts:** precompute a feed of ~200 recent post IDs per user (fan-out on write); fall back to the naive query for deeper paging.
- **Hard problem 2, accounts with huge follower counts:** queue fan-out in SQS with a worker fleet; **hybrid**: skip precomputation for celebrities and merge their posts at read time.
- **Hard problem 3, hot posts:** Redis cache keyed by post ID, **replicated rather than sharded**, so a viral post's load is spread across N instances.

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
- Users can create posts.
- Users can follow other users.
- Users view a **reverse-chronological feed** of posts from users they follow.
- Users can page through the feed.

### Non-Functional
- **High availability with eventual consistency** (up to ~**1 minute** of staleness).
- Post creation and feed reads **< 500 ms**.
- Scale to **2B users**.
- Unlimited follows and followers.

### Out of Scope
- Likes, comments, private posts.

---

## 2. Capacity & Scale Estimations

| Metric | Calculation | Result |
| :--- | :--- | :--- |
| Users | source assumption | **2B** |
| Precomputed feed entry | one post ID | **~10 B** |
| Feed per user | 200 IDs × 10 B | **~2 KB** |
| Total precomputed feeds | 2B × 2 KB | **~4 TB** (DynamoDB, not RAM) |
| Follow cap used as a product lever | Facebook's friend limit | **5,000** |
| Latency | posting and feed reads | **< 500 ms**, staleness up to 1 minute |

> Source gives no QPS numbers; the design is argued from scale shape (many follows, many followers, hot posts) rather than raw rates.

---

## 3. Core Entities & Data Model

**Entities:** User, Follow (a unidirectional link), Post.

### DynamoDB tables
```
Post              PK: postId     attrs: creatorId, content, createdAt
                  GSI: creatorId (PK) + createdAt (SK)          -- a user's posts, newest first
Follow            PK: followerId  SK: followedId   attrs: isCelebrity (flag on the followed user)
                  GSI: followedId (PK) + followerId (SK)        -- who follows X (for fan-out)
PrecomputedFeed   PK: userId      attrs: postIds[] (~200 most recent)
```
See [DynamoDB](../databases/dynamodb.md).

---

## 4. API Design

- `POST /posts` with `{ "content": "Hello world" }` → `{ "postId": "p_123" }`.
- `PUT /users/{id}/follow` (idempotent; unfollow would be `DELETE`, out of scope).
- `GET /feed?pageSize=20&cursor=<timestamp>` → posts plus `nextCursor`. The **cursor is a timestamp**, so each page returns posts older than it.

```json
{ "posts": [{ "postId": "p_123", "creatorId": "u_42", "content": "Hello world", "createdAt": 1762081200 }], "nextCursor": 1762081100 }
```
Errors: `400` invalid input, `401` unauthenticated, `404` user not found. Identity comes from the session/JWT, never the request body. See [API design](../fundamentals/api-design.md).

---

## 5. Architecture & Diagrams

> The source page's "Final Design" diagram is not stored in this repo. The flowchart below is rebuilt from that diagram's labels: Client → API Gateway → Post / Feed / Follow services; async Feed Workers fed by "Post Create"; DynamoDB tables Posts (+ Post GSI), Follow (+ Follow GSI) and PrecomputedFeed; and a **redundant** Redis Post Cache (two cache copies, not shards).

```mermaid
flowchart LR
    C[Client] --> GW["API Gateway"]
    GW --> PS[Post Service]
    GW --> FS[Feed Service]
    GW --> FOLS[Follow Service]

    PS --> POSTS[("DynamoDB: Posts<br/>+ Post GSI")]
    PS -- "Post Create" --> Q[["SQS"]]
    Q --> FW["Feed Workers<br/>(async, many)"]
    FW --> FOL
    FW --> PF

    FOLS --> FOL[("DynamoDB: Follow<br/>+ Follow GSI")]

    FS --> PF[("DynamoDB: PrecomputedFeed")]
    FS -- "celebrity follows,<br/>merged at read time" --> POSTS
    FS --> PC1[("Redis Post Cache<br/>copy A")]
    FS --> PC2[("Redis Post Cache<br/>copy B")]
    PC1 -- "miss" --> POSTS
    PC2 -- "miss" --> POSTS
```

Background: [caching](../fundamentals/caching.md), [message queues](../fundamentals/message-queues.md).

---

## 6. Core Flows

### Flow 1: Naive design (baseline in the source)
1. Post Service writes the post to DynamoDB.
2. Feed Service reads who the user follows, queries each followee's posts via the `Post` GSI (`creatorId`, `createdAt`), merges and sorts, then pages with the timestamp cursor.

This is flagged as non-scalable: many follows, many posts per account, large merged sets.

### Flow 2: Publish a post (final design)
1. Post Service writes the `Post` row and enqueues a fan-out job on SQS (at-least-once).
2. Workers read the author's followers from the `Follow` GSI (large fan-outs are **split** into chunks) and prepend the `postId` to each follower's `PrecomputedFeed` (trimmed to ~200).
3. If the author is flagged as a celebrity, **skip** this step.

### Flow 3: Read the feed (final design)
1. Feed Service loads the user's `PrecomputedFeed` (≈ 200 IDs).
2. Fetches the user's followed **celebrities** (flag on `Follow`) and their recent posts from the `Post` GSI.
3. Merges both lists by time, hydrates the posts from the replicated Redis cache (miss → DynamoDB), returns a page plus `nextCursor`.
4. For paging beyond the precomputed list, fall back to the naive query.

### Flow 4: Follow
`PUT /users/{id}/follow` inserts the `Follow` row; the followee's celebrity flag is derived from follower count.

---

## 7. Deep Dives, Fault Tolerance & Scale

### 7.1 Users following many accounts (fan-out on read is too slow)
Precompute a `PrecomputedFeed` per user holding ~200 recent post IDs. Fall back to the naive query for deeper paging.

### 7.2 Users with many followers (fan-out on write is too heavy)
- **Bad:** the Post Service writes to every follower directly: overloads a single host and is too slow.
- **Good:** queue the fan-out in **SQS** (at-least-once) and process with a worker fleet; split large fan-outs.
- **Great (hybrid):** skip precomputation for celebrities (flag on the Follow table) and merge their recent posts at read time. Product limits such as Facebook's 5,000-friend cap also bound the problem.

### 7.3 Hot keys on post reads
- **Good:** Redis cache keyed by post ID with a long TTL and LRU eviction; invalidate on edit. Viral posts can still make a hot shard.
- **Great:** **replicate the cache** (not shard it) behind a load balancer. Any instance serves any post, so a hot post's load spreads across N instances without coordination. Trade-off: more initial cache misses.

### 7.4 Failure handling
- Workers are idempotent (re-prepending an existing `postId` is a no-op after dedupe), so SQS redelivery is safe.
- Feed is eventually consistent (up to ~1 minute), so queue lag is tolerable; alert when queue age approaches that bound.
- A lost `PrecomputedFeed` is rebuilt with the naive query.

> 💡 **Note (my addition, better):** skip fan-out for followers who have not opened the app in ~30 days (keep their `PrecomputedFeed` empty and rebuild on next login using the naive query). It cuts fan-out writes substantially at 2B users and costs inactive users one slower first load. Compatible with the source design.

### 7.5 Observability
SQS oldest-message age, fan-out worker error rate, feed p99, cache hit ratio per replica.

---

## 8. Trade-off Matrix

| Decision | Chosen | Alternatives | Why alternatives lose |
| :--- | :--- | :--- | :--- |
| Feed construction | **Hybrid** (precomputed + celebrity merge) | Pure fan-out on read; pure fan-out on write | Pure read does many queries per open and fails at scale; pure write explodes for accounts with millions of followers. |
| Feed storage | **DynamoDB PrecomputedFeed (~4 TB)** | All feeds in Redis | 4 TB in RAM is costly; DynamoDB meets the 500 ms target. |
| Fan-out transport | **SQS + worker fleet** | Posting service writes directly | Direct writes overload one host and are slow; a queue absorbs bursts and retries. Kafka would also work (on par), but SQS is simpler for pure work-queue semantics. |
| Hot post reads | **Replicated Redis cache** | Sharded Redis cache | Sharding keeps a viral post on one node; replicas spread the load. |
| Pagination | **Timestamp cursor** | Offset / limit | Offsets drift when new posts arrive and get slow deep in the feed. |
