# 🧮 Back-of-the-Envelope Estimation

## TL;DR

| Want | Formula |
| --- | --- |
| Average QPS | `DAU × actions/user/day ÷ 86,400` (≈ ÷ 10^5) |
| Peak QPS | `avg QPS × 2-3` (spiky/social: up to 5-10x) |
| Storage / year | `writes/day × bytes/record × 365 × replication factor` |
| Bandwidth | `QPS × payload size` (bytes/s → ×8 for bits/s) |
| Cache size | Cache the hot ~20% of daily data (80/20 rule) |
| Servers | `peak QPS ÷ QPS per server`, then add ~30-50% headroom + N+1 redundancy |

Round aggressively (86,400 → 100,000; 365 → 400). The goal is the **order of magnitude** and a defensible decision, not a precise answer.

## Contents
1. [Formulas](#1-formulas)
2. [Worked example: URL shortener](#2-worked-example-url-shortener)
3. [Worked example: Chat](#3-worked-example-chat)
4. [Worked example: Video upload](#4-worked-example-video-upload)
5. [Interview Gotchas](#interview-gotchas)
6. [Related](#related)

## 1. Formulas

| Quantity | Formula | Note |
| --- | --- | --- |
| Requests/sec (avg) | `DAU × reqs per user per day ÷ 86,400` | Use 10^5 for speed |
| Peak QPS | `avg × peak factor` | Peak factor typically 2-3x |
| Read:write ratio | Assume it explicitly | e.g. 100:1 for URL shortener, 10:1 for social feed |
| Storage per day | `new records/day × avg record size` | |
| Storage for N years | `per day × 365 × N` | Add **3x** if replicated 3 ways |
| Bandwidth in/out | `QPS × avg payload` | Ingress and egress separately |
| Cache memory | `daily unique read data × 0.2` | 80% of reads hit 20% of data |
| Cache hit rate target | 90-99% | Lower means the cache is not paying for itself |
| Servers | `peak QPS ÷ per-server QPS` | ~1k-5k RPS for a typical app server |
| DB shards | `max(storage ÷ ~1-4 TB per node, write QPS ÷ per-node write capacity)` | See [numbers](latency-and-scale-numbers.md) |
| Concurrent connections | `DAU × fraction online at peak` | Drives WebSocket server count |

**Procedure:** state assumptions → traffic → storage → bandwidth → cache → servers → sanity check against the design.

## 2. Worked Example: URL Shortener

**Assumptions**
- 100M new URLs/month, read:write = 100:1, record ≈ 500 bytes (short code, long URL, created_at, user_id), keep data 5 years.

**Step 1: Write QPS**
- 100M/month ÷ (30 × 86,400 ≈ 2.6M s) ≈ **~40 writes/s**
- Peak ×3 ≈ **~120 writes/s**

**Step 2: Read QPS**
- 40 × 100 = **4,000 reads/s** average
- Peak ×3 ≈ **12,000 reads/s**

**Step 3: Storage**
- 100M/month × 12 × 5 years = **6B URLs**
- 6B × 500 B = **3 TB** raw (≈ 9 TB with 3x replication)
- Fits a handful of nodes; sharding is optional for size, but reads justify replicas/cache.

**Step 4: Short code length**
- Base62 (a-z, A-Z, 0-9): 62^7 ≈ 3.5 × 10^12 > 6B → **7 characters** is plenty.

**Step 5: Bandwidth**
- Read response ~500 B (redirect): 4,000 × 500 B = **2 MB/s** egress. Trivial.

**Step 6: Cache**
- Reads/day = 4,000 × 86,400 ≈ 350M. If 20% of URLs are hot and ~200 B cached each:
  350M × 0.2 × 200 B ≈ **14 GB**, which fits one Redis node, or two for HA.

**Step 7: Servers**
- Peak 12k reads/s, mostly served by cache. ~3-4 app servers (+ redundancy → 5-6).

**Conclusion:** read-heavy, small data → cache-aside Redis + a replicated KV/SQL store. No exotic infra needed.

## 3. Worked Example: Chat

**Assumptions**
- 50M DAU, 40 messages sent/user/day, avg message 100 bytes (+ ~100 B metadata → ~200 B), 20% of users online at peak, retention 1 year.

**Step 1: Message QPS**
- 50M × 40 = 2B messages/day ÷ 86,400 ≈ **~23k msgs/s** average
- Peak ×3 ≈ **~70k msgs/s**

**Step 2: Storage**
- 2B/day × 200 B = **400 GB/day**
- × 365 ≈ **~146 TB/year** (≈ 440 TB with 3x replication)
- This needs a sharded wide-column/KV store (e.g. Cassandra/DynamoDB), partitioned by `conversation_id`.

**Step 3: Concurrent connections**
- 50M × 20% = **10M concurrent WebSockets**
- At ~50k connections per server → **~200 gateway servers** (+ headroom → ~250).

**Step 4: Bandwidth**
- Fan-out: delivery for a 1:1 chat = 2 recipients' devices incl. sender sync. Say avg 2 deliveries per message.
- 70k peak × 200 B × 2 ≈ **28 MB/s** (~225 Mbps). Fine across the fleet. Group chats multiply this by group size.

**Step 5: Cache**
- Cache recent messages for active conversations: say last 50 messages × 200 B × 10M active convos ≈ **100 GB**, which is a small Redis cluster.

**Conclusion:** the hard parts are connection count (10M sockets) and write volume (70k/s sharded), not bandwidth.

## 4. Worked Example: Video Upload

**Assumptions**
- 10M DAU, 1% upload one video per day = **100k uploads/day**, avg raw 200 MB, transcoded into ~5 renditions totalling ≈ 1.5x original size (≈ 300 MB), each video watched ~50 times, keep forever.

**Step 1: Upload QPS**
- 100k ÷ 86,400 ≈ **~1.2 uploads/s**, peak ×5 ≈ **~6/s** (low QPS but heavy payload).

**Step 2: Ingress bandwidth**
- 6/s × 200 MB = **1.2 GB/s** peak ≈ **~10 Gbps**. Needs direct-to-object-storage uploads (presigned/multipart), not through app servers.

**Step 3: Storage**
- Raw: 100k × 200 MB = **20 TB/day**
- Transcoded: 100k × 300 MB = **30 TB/day**
- Total ≈ **50 TB/day → ~18 PB/year** (before replication/erasure coding, so object storage like S3).

**Step 4: Egress (watch) bandwidth**
- Views/day = 100k × 50 = 5M views. Average watched ≈ 50 MB (partial watch of a rendition).
- 5M × 50 MB = **250 TB/day** ≈ **~2.9 GB/s** average (~23 Gbps), peak ×3 ≈ **~70 Gbps**. This must be served by a **CDN**; origin cannot take it.

**Step 5: Transcoding compute**
- Assume a 200 MB video takes ~2 min of one worker for all renditions → 100k × 2 min = 200k worker-min/day ≈ 140 workers busy on average → **~300 workers at peak** (queue-driven, autoscaled).

**Conclusion:** storage and egress dominate. Use object storage + CDN + async queue-based transcoding.

## Interview Gotchas

- **Skipping assumptions.** State DAU, read:write ratio and record size out loud first; the interviewer can correct them cheaply.
- **Forgetting peak factor.** Average QPS sizes nothing; capacity is planned for peak.
- **Forgetting replication** (x3) in storage totals.
- **Over-precision.** "3.14 TB" is a red flag; say "~3 TB".
- **Not using the result.** Always end with "so therefore": e.g. 40 write QPS means no sharding needed; 70k write QPS means partition the store.
- **Bits vs bytes** in bandwidth math (Gbps ÷ 8 = GB/s).
- **Follow-up: "What if traffic 10x?"** Re-scale the numbers, then identify which component breaks first (usually DB writes or connection count).

## Related

- [Latency & scale numbers](latency-and-scale-numbers.md)
- [Choosing DB, cache, queue](choosing-db-cache-queue.md)
- [Interview framework checklist](interview-framework-checklist.md)
- [Caching](../fundamentals/caching.md)
- [Use cases](../use-cases.md)
