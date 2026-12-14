# 🌍 CDN (Content Delivery Network) Cheat Sheet

## TL;DR

| Topic | One-liner |
| --- | --- |
| Purpose | Serve content from an edge near the user: lower latency, offload origin, absorb traffic spikes/DDoS |
| Default | **Pull CDN**: edge fetches from origin on first miss, then caches |
| Push | You upload content to the CDN ahead of time; for large, rarely changing files |
| Cache key | URL (+ selected query params/headers). Wrong key = low hit rate or wrong content |
| Invalidation | Prefer **versioned URLs** (`app.9f3c.js`) over purging |
| Origin shield | A mid-tier cache that collapses edge misses into one origin request |
| Signed URLs | Time-limited, tamper-proof access to private content |
| Doesn't help | Highly dynamic/personalised responses, write-heavy traffic, tiny single-region audiences |

## Contents
1. [Push vs pull](#1-push-vs-pull)
2. [Cache keys & TTLs](#2-cache-keys-and-ttls)
3. [Invalidation](#3-invalidation)
4. [Edge, regional cache & origin shield](#4-edge-regional-cache-and-origin-shield)
5. [Signed URLs & security](#5-signed-urls-and-security)
6. [When a CDN does not help](#6-when-a-cdn-does-not-help)
7. [Interview Gotchas](#interview-gotchas)
8. [Related](#related)

## 1. Push vs Pull

| | **Pull (origin pull)** | **Push** |
| --- | --- | --- |
| How | First request misses at the edge → CDN fetches from origin → caches per TTL | You upload files to CDN storage; origin is the CDN |
| Ops effort | Low (point CDN at origin) | Higher (upload and sync pipeline, you manage expiry) |
| First request | Slower (cold miss) | Fast, already placed |
| Storage cost | Only popular content cached | Everything uploaded, even unused |
| Best for | Websites, APIs with cacheable GETs, most workloads | Large software releases, video libraries, predictable launches |

Pre-warming a pull CDN (requesting URLs before a launch) approximates push.

```mermaid
flowchart LR
    U["User"] --> E["Edge PoP"]
    E -- "hit" --> U
    E -- "miss" --> S["Origin shield (regional)"]
    S -- "miss" --> O["Origin (S3 / app servers)"]
    O --> S --> E
```

## 2. Cache Keys and TTLs

| Concept | Guidance |
| --- | --- |
| **Cache key** | Default: scheme + host + path + query string. Normalise it: ignore tracking params (`utm_*`), sort params, lowercase host |
| **Vary** | `Vary: Accept-Encoding` is fine; `Vary: Cookie` or `User-Agent` explodes the key space and kills hit ratio |
| **Include in key only what changes the response** | e.g. `Accept-Language`, device class, not the whole cookie jar |
| **Cache-Control** | `public, max-age=31536000, immutable` for fingerprinted assets; `no-store` for sensitive data |
| **`s-maxage`** | TTL for shared caches (CDN) separately from browsers (`max-age`) |
| **`stale-while-revalidate`** | Serve stale while refreshing in the background (hides latency spikes) |
| **`stale-if-error`** | Serve stale if origin is down (resilience win) |
| **ETag / Last-Modified** | Conditional revalidation (304 Not Modified) saves bandwidth |

| Content | Typical TTL |
| --- | --- |
| Fingerprinted JS/CSS/images | 1 year, immutable |
| Un-versioned images | Hours to days |
| HTML pages | Seconds to minutes (or `no-cache` with revalidation) |
| Public API GETs (catalog, feeds) | 5-60 seconds, even a short TTL absorbs a spike |
| Video segments (HLS/DASH) | Long for VOD; a few seconds for live playlists |

Target hit ratio: **> 90%** for static assets. Monitor edge hit ratio and origin offload %.

## 3. Invalidation

| Method | Pros | Cons |
| --- | --- | --- |
| **Versioned / fingerprinted URLs** (`style.abc123.css`) | Instant, no purge, cache forever | Requires a build step; HTML must still be short-lived to reference new names |
| **Purge by URL / path** | Precise | Propagation takes seconds to minutes; API rate limits and cost on some CDNs |
| **Purge by tag / surrogate key** | Invalidate groups (all pages of product 42) | Needs a CDN that supports it (Fastly, Cloudflare Enterprise, etc.) |
| **Short TTL** | Simple | More origin traffic |
| **Soft purge** (mark stale, serve while revalidating) | No origin spike | Briefly stale |

Rule: **don't rely on purging as the main mechanism.** Use immutable URLs for assets, short TTLs or tag-purge for content that changes.

## 4. Edge, Regional Cache and Origin Shield

| Tier | Role |
| --- | --- |
| **Edge PoP** | Closest to users; thousands of locations; small cache per PoP |
| **Regional / mid-tier cache** | Larger cache that aggregates several PoPs, so fewer misses reach origin |
| **Origin shield** | Designated single tier in front of origin; all PoP misses funnel through it, so **one** origin fetch per object (request collapsing) |
| **Origin** | Source of truth (S3 bucket, load balancer + app servers) |

Why shield: popular object expires → 200 PoPs all miss → without shield, 200 requests hit origin. With shield, 1. It also raises overall hit ratio. Costs a little extra latency on a miss.

Other edge features: TLS termination near users, HTTP/2-3, compression (Brotli/gzip), image resizing, edge compute (Workers, Lambda@Edge) for A/B tests, auth checks and redirects, WAF/DDoS protection.

## 5. Signed URLs and Security

| Mechanism | Use |
| --- | --- |
| **Signed URL** | URL carries expiry + signature (HMAC/RSA) for one object; good for paid downloads, private media |
| **Signed cookies** | Grant access to many objects (e.g. all HLS segments of a video) |
| **Origin access control** | Make S3 private; allow only the CDN to read (OAC/OAI), so nobody bypasses the CDN |
| **Token auth at edge** | Validate JWT in edge function before serving |
| **Hotlink protection** | Check Referer / signed token |

Include expiry (minutes to hours) and optionally IP or path scope in the signature. Cache key should **not** include the signature, or each signed URL becomes a unique cache entry (normalise it, so the same object caches once).

## 6. When a CDN Does NOT Help

- **Personalised or per-user responses** (unless using edge compute or caching fragments); `Cache-Control: private` content isn't shared.
- **Write-heavy / POST traffic** (still useful as a TLS/connection terminator, but no caching).
- **Low cache-hit workloads**: long-tail content requested once.
- **Users all in one region next to your origin**; the gain is small.
- **Real-time bidirectional streams** (WebSockets pass through but are not cached).
- **Highly volatile data** needing strict freshness (stock ticks, auctions in the last seconds).
- **Misconfigured keys/cookies** that make every request unique (negative caching of errors can also backfire).

## Interview Gotchas

- **"How do you update a cached file?"** Versioned URLs (cache-bust), not purges.
- **"Push or pull?"** Pull by default; push for huge predictable assets. Explain cold-miss behaviour.
- **"Origin got hammered after a purge/expiry. Why?"** Thundering herd; use origin shield, request collapsing, `stale-while-revalidate`, jittered TTLs.
- **"How do you serve private video?"** Private bucket + CDN with signed URLs/cookies + short expiry.
- **"Can you cache an API?"** Yes for public GETs with short TTLs; key by relevant params; never cache user-specific data under a shared key.
- **"Why is the hit ratio low?"** Cache-key fragmentation (cookies, query params, `Vary`).
- **"CDN down?"** Multi-CDN or DNS failover; origin must survive reduced offload for a while, so size for it.
- **Cost model:** egress is billed per GB; CDN egress is typically cheaper than direct cloud egress, which is another reason to use one.

## Related

- [Caching](caching.md)
- [Networking](networking.md)
- [Load balancing & gateways](load-balancing-gateways.md)
- [Security & auth](security-auth.md)
- [Consistent hashing](consistent-hashing.md)
- [Back-of-envelope estimation (video example)](../quick-reference/back-of-envelope-estimation.md)
