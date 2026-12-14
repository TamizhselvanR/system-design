# 🔗 URL Shortener (Bitly) - System Design

> ℹ️ Aligned to the Hello Interview breakdown: [Design a URL Shortener Like Bitly](https://www.hellointerview.com/learn/system-design/problem-breakdowns/bitly). Numbers, API and technology choices follow that page.
> 💡 Blocks marked **Note (my addition)** are ideas I judged better than or on par with the source; everything else mirrors it.

## TL;DR

- **What:** Turn a long URL into a short code and redirect visitors to the original, at a ~1,000:1 read:write ratio.
- **Components:** Client, API Gateway / Load Balancer, separate Write (Primary) and Read (Redirect) services, Redis cache + Redis counter, PostgreSQL, optional CDN / edge.
- **Hard problem 1, unique short codes:** a global counter (Redis `INCR`) encoded in base62; no collision checks needed.
- **Hard problem 2, redirects under 100 ms:** primary key index on the code, then an in-memory cache (LRU, TTL), then CDN / edge for popular links.
- **Hard problem 3, scaling to 100M DAU and 1B URLs:** split read/write services, batch counter allocation (1,000 per fetch), Redis Sentinel/Cluster for the counter, disjoint counter ranges per region.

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
- Users submit a long URL and receive a short URL.
- Optional: a custom alias and an expiration date.
- Visiting a short URL redirects to the original URL.

### Non-Functional
- Each short code is unique and maps to exactly one long URL.
- Redirect latency **< 100 ms**.
- **99.99% availability**, favouring availability over consistency.
- Scale to **1B shortened URLs** and **100M DAU**.
- Read-heavy: about **1,000 reads per write**.

### Out of Scope
- User accounts, click analytics, real-time analytics consistency, spam and malicious-URL filtering.

---

## 2. Capacity & Scale Estimations

| Metric | Calculation | Result |
| :--- | :--- | :--- |
| Redirects/day | 100M DAU × 5 | **500M/day** |
| Avg redirect QPS | 500M / 86,400 | **≈ 5,800/s** |
| Peak redirect QPS | 100× spike (viral link) | **≈ 600K/s** |
| New URLs/day | 500M / ~5,000 (write ≈ 1/1,000 reads, rounded) | **~100K/day ≈ 1 write/s** |
| Row size | code + long URL + metadata ≈ 200 B, rounded up to 500 B | 500 B |
| Storage | 1B × 500 B | **≈ 500 GB** (one Postgres instance is enough) |
| Code length | 62^6 ≈ 56 B ≥ 1B | **6 chars** (7 chars = 3.5 T gives headroom) |
| Lookup cost | RAM ≈ 100 ns, SSD ≈ 0.1 ms, HDD ≈ 10 ms | cache in RAM, store on SSD |

---

## 3. Core Entities & Data Model

**Entities:** Original URL, Short URL, User.

### 3.1 PostgreSQL (single instance with replicas and backups)
```sql
CREATE TABLE urls (
  short_code   VARCHAR(8) PRIMARY KEY,   -- PK gives the B-tree index used by redirects: O(log n)
  long_url     TEXT NOT NULL,
  custom_alias BOOLEAN DEFAULT FALSE,
  user_id      UUID,
  created_at   TIMESTAMPTZ DEFAULT now(),
  expires_at   TIMESTAMPTZ               -- NULL = never
);
```
See [SQL notes](../databases/sql.md) and [SQL vs NoSQL master](../databases/master.md).

### 3.2 Redis
- Cache: `url:{short_code}` → long URL, LRU eviction, TTL aligned to `expires_at`.
- Counter: `INCR url:counter` (global, unique value per call).

> 💡 **Note (my addition):** negative-cache unknown codes for ~60 s (`url:{code}` = `__MISSING__`) so scanners enumerating random codes do not all fall through to Postgres. Cheap and on par with the source's caching approach.

---

## 4. API Design

Server-side derives user identity (from the session/JWT) and timestamps; it never trusts client-supplied values.

### `POST /urls`
```json
{ "long_url": "https://example.com/very/long/path?a=1", "custom_alias": "summer-sale", "expiration_date": "2027-01-01T00:00:00Z" }
```
`201 Created`:
```json
{ "short_url": "https://sho.rt/aZ3k9Q" }
```
Errors: `400` invalid URL, `409` alias already used.

### `GET /{short_code}`
`302 Found` with `Location: <long_url>`. `404` unknown, `410 Gone` if expired.

> 💡 **Note (my addition):** accept an `Idempotency-Key` header on `POST /urls` so a client retry returns the same short URL instead of consuming another counter value. Compatible with the source design; the source leaves idempotency open (it mentions de-duplicating identical long URLs as optional).

---

## 5. Architecture & Diagrams

> The source page's "Final Design" diagram is not stored in this repo. The flowchart below is rebuilt from that diagram's labels: Client → API Gateway → separate **Write Service** and **Read Service**; the Write Service gets the latest count from a **global counter**; the Read Service checks a **cache keyed by `short_code`** before the database; one `Urls` table. A CDN / edge in front is an optional extra from the text, not part of that diagram.

```mermaid
flowchart LR
    C[Client] --> GW["API Gateway"]
    GW --> WS[Write Service]
    GW --> RS[Read Service]
    WS -- "get latest count<br/>(batches of 1,000)" --> CNT[("Global counter<br/>Redis INCR")]
    WS --> DB[("Database: Urls<br/>PostgreSQL, primary + replicas")]
    RS --> CACHE[("Cache<br/>key: short_code")]
    CACHE -- "miss" --> DB
```

Gateway and LB background: [load balancing & gateways](../fundamentals/load-balancing-gateways.md). Caching background: [caching](../fundamentals/caching.md).

---

## 6. Core Flows

### Flow 1: Create a short URL
1. Client `POST /urls` through the gateway.
2. Write Service validates the URL (scheme, length).
3. **Custom alias given:** check it is unused (insert with the alias as the primary key; `409` on conflict).
4. **Otherwise:** take the next value from the local batch of counter values (fetched from Redis `INCR` in blocks of 1,000), base62-encode it.
5. Insert `(short_code, long_url, expires_at, ...)` into PostgreSQL.
6. Return the short URL.

### Flow 2: Redirect
1. Client requests `GET /{short_code}` (an edge/CDN may answer popular codes).
2. Read Service checks the Redis cache. Hit: use it. Miss: query Postgres by primary key, then fill the cache.
3. If `expires_at` has passed return `410 Gone`.
4. Respond `302` with `Location`.

**301 vs 302:** use **302** so browsers do not cache the redirect; requests keep reaching the server, which allows updating or expiring a link and tracking clicks later. 301 is cached permanently.

---

## 7. Deep Dives, Fault Tolerance & Scale

### 7.1 Short code generation (options in the source)
- **Prefix of the long URL:** rejected, different URLs share prefixes and collide.
- **Hash (SHA-256 → base62, first N chars):** collisions handled with a `UNIQUE` constraint, bounded retries, optionally a salt. Collision odds grow as the table fills.
- **Unique counter + base62 (chosen):** Redis `INCR` returns unique integers, so no collision handling. Drawbacks: codes are predictable and grow in length over time.
- **Custom aliases:** prefix generated codes or keep a separate namespace so aliases never clash with generated codes.

> 💡 **Note (my addition):** to fix the predictability drawback, run the counter through a reversible scramble (XOR with a secret, then a multiply-by-odd-constant modulo 62^6) before encoding. Same uniqueness guarantee, no ordering leak. This is the "reversible transform" mitigation the source mentions, spelled out.

### 7.2 Fast redirects
1. **Index:** `short_code` is the primary key, so lookups use the B-tree (O(log n)) rather than a table scan.
2. **In-memory cache:** Redis or Memcached, LRU eviction, TTL matched to URL expiry.
3. **CDN and edge compute** (Cloudflare Workers, Lambda@Edge): serve popular codes close to users, at the cost of more complexity and money.

### 7.3 Scaling
- **Split Read and Write services** and scale each horizontally (reads are ~1,000× more frequent).
- **Counter:** one centralized Redis counter shared by all write instances. Each instance fetches **batches of 1,000** values, which cuts Redis calls 1,000×. Lost values on crash are fine; only uniqueness matters.
- **Counter HA:** Redis Sentinel or Cluster with replication; accept that a failover may skip some values.
- **Multi-region:** give each region a **disjoint counter range**, so regions never collide and need no cross-region coordination.
- **Storage:** 500 GB fits a single Postgres; add read replicas and backups for availability.

### 7.4 Failure modes
| Failure | Behaviour |
| :--- | :--- |
| Redis cache down | Reads fall back to Postgres (slower but available); protect with a circuit breaker. |
| Redis counter down | Write instances keep issuing codes from their current batch; failover promotes a replica. |
| Postgres primary down | Promote a replica; redirects continue from cache and replicas. |

---

## 8. Trade-off Matrix

| Decision | Chosen | Alternatives | Why alternatives lose |
| :--- | :--- | :--- | :--- |
| Code generation | **Counter + base62** | Hash + UNIQUE + retry; long-URL prefix | Hash needs collision handling and retries as the table fills; prefix collides immediately. Counter is collision-free. |
| Counter | **Redis `INCR` with batching** | DB auto-increment; ZooKeeper ranges | A DB sequence is a bottleneck on every write; ZooKeeper adds operational weight. Redis batches make it ~1,000× cheaper. |
| Storage | **PostgreSQL** | DynamoDB, Cassandra | 500 GB and ~1 write/s need nothing distributed. Postgres is simpler and has a primary-key index. NoSQL only pays off far beyond 1B rows. |
| Redirect speed | **Cache + CDN/edge** | DB only | At 600K peak QPS and a 100 ms target, disk hits are too slow. |
| Redirect status | **302** | 301 | 301 is cached forever by browsers, so expiry and updates would stop working. |
