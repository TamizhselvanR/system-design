# ⚡ Caching Architecture & Strategies Cheat Sheet

## TL;DR

- Cache in layers: client → CDN → gateway/proxy → distributed cache (Redis) → local in-process.
- Patterns: **cache-aside** (lazy), **write-through** (fresh, slower writes), **write-behind** (fast writes, risk of loss).
- Eviction: **LRU** (default), LFU, FIFO, plus per-key **TTL**.
- Failure modes: **stampede** → mutex or early refresh; **avalanche** → jitter on TTLs; **penetration** → cache nulls or a Bloom filter.

**Core Concept:** Caching is the primary defense against high latency and database crashes. A senior approach requires layering, strategic writing patterns, and protecting against catastrophic failure modes.

## 1. Multi-Layer Topology

- **Client-Side:** Browser or mobile memory (bypasses network entirely).
- **CDN / Edge:** Caches static assets globally, closest to the user (Cloudflare, CloudFront).
- **Reverse Proxy / API Gateway:** Catches traffic at the infrastructure edge (Nginx, Envoy).
- **Distributed Cache:** Shared pool for sessions and hot data across microservices (Redis, Memcached).
- **Local Cache (In-Memory):** In-process RAM with zero network overhead, but prone to cross-replica sync issues.

## 2. Read & Write Patterns

| **Pattern** | **How It Works** | **Best Used For** | **Trade-Off** |
| --- | --- | --- | --- |
| **Cache-Aside** (Lazy) | App checks cache -> if miss, queries DB -> updates cache. | Standard read-heavy services (minor staleness is acceptable). | First request is always slow; potential for stale data. |
| **Write-Through** | App writes to cache, which synchronously updates DB. | When data consistency and freshness are mission-critical. | Higher write latency (hits both layers). |
| **Write-Behind** | App writes to cache; asynchronously flushes to DB in batches. | Handling massive write spikes (e.g., real-time metrics). | Risk of data loss if cache crashes before flushing to DB. |

## 3. Eviction Policies (When RAM Fills Up)

- **LRU (Least Recently Used):** Drops items untouched for the longest time (Industry Standard).
- **LFU (Least Frequently Used):** Drops items with the lowest access count, regardless of recency.
- **FIFO (First In, First Out):** Drops the oldest added items first.
- **TTL (Time To Live):** Hard expiration timer per key (e.g., sessions expire in 30 mins).

## 4. Production Pitfalls & Fixes (Senior Red Flags)

- **Cache Stampede (Thundering Herd):** A popular key expires, and thousands of concurrent misses instantly crash the database. **Fix:** Use Mutex Locks (allow only one thread to repopulate while others wait) or Probabilistic Early Expiration.
- **Cache Avalanche:** Thousands of keys with the exact same TTL expire simultaneously, shifting 100% of the load to the database at once. **Fix:** Add "Jitter" (randomized time offsets) to TTLs so keys expire gradually.
- **Cache Penetration:** Bots spam requests for non-existent data, bypassing the cache entirely to hammer the database. **Fix:** Use Negative Caching (cache NULL results temporarily) or Bloom Filters (fast check for non-existence before querying).

## Related

- [CDN](cdn.md)
- [Resilience patterns](resilience-patterns.md)
- [Choosing a cache strategy](../quick-reference/choosing-db-cache-queue.md)
