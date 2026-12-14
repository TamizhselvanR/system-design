# ⏱️ Latency & Scale Numbers Cheat Sheet

## TL;DR

| Rule | Value |
| --- | --- |
| Memory vs SSD vs network | RAM ~100 ns, SSD ~100 µs, same-DC round trip ~0.5 ms, cross-region ~50-150 ms |
| Each step down is | ~1000x slower (RAM → SSD → network → cross-continent) |
| Seconds per day | ~86,400 (≈ 10^5) |
| 1M req/day | ≈ 12 QPS |
| Single Redis node | ~100k ops/sec |
| Single Postgres node | ~10k-ish simple QPS (workload dependent) |
| 99.9% uptime | ~8.8 h downtime/year |

Numbers are **order-of-magnitude**. In interviews say "roughly" and show the arithmetic, never claim false precision.

## Contents
1. [Latency numbers](#1-latency-numbers)
2. [Units & powers of two/ten](#2-units--powers-of-twoten)
3. [Typical throughput per component](#3-typical-throughput-per-component)
4. [Availability nines](#4-availability-nines)
5. [Interview Gotchas](#interview-gotchas)
6. [Related](#related)

## 1. Latency Numbers

| Operation | Approx. latency | Mental model |
| --- | --- | --- |
| L1 cache reference | ~1 ns | Instant |
| L2 cache reference | ~4 ns | |
| Mutex lock/unlock | ~20-25 ns | |
| Main memory (RAM) reference | ~100 ns | 100x L1 |
| Compress 1 KB (Snappy/zstd) | ~2-10 µs | |
| Send 1 KB over 1 Gbps network | ~10 µs | |
| Read 4 KB random from NVMe SSD | ~20-100 µs | |
| Read 1 MB sequentially from RAM | ~10-50 µs | |
| Round trip within same datacenter | ~0.5 ms | |
| Read 1 MB sequentially from SSD | ~0.2-1 ms | |
| HDD disk seek | ~5-10 ms | Avoid random IO on HDD |
| Read 1 MB sequentially from HDD | ~2-5 ms | |
| Redis GET (same AZ, incl. network) | ~0.2-1 ms | |
| Postgres indexed point query | ~1-5 ms | |
| Round trip same continent (e.g. US East ↔ West) | ~60-80 ms | |
| Round trip cross-continent (US ↔ EU) | ~80-150 ms | |
| Round trip US ↔ Asia-Pacific | ~150-250 ms | |
| TLS handshake (full, cross-region) | 2+ round trips | Reuse connections |

**Takeaways**
- Memory is fast, disk is slow, network is slower, **cross-region is the slowest thing you can do synchronously**.
- Sequential IO is orders of magnitude faster than random IO (why Kafka and LSM trees append).
- Compress before sending when bandwidth is the bottleneck, since CPU is cheaper than the network.
- One request that fans out to N serial calls costs N × latency. Parallelise, or cache.

## 2. Units & Powers of Two/Ten

| Power | Exact | Approx. | Name |
| --- | --- | --- | --- |
| 2^10 | 1,024 | 10^3 | 1 KB |
| 2^20 | 1,048,576 | 10^6 | 1 MB |
| 2^30 | ~1.07 × 10^9 | 10^9 | 1 GB |
| 2^40 | ~1.1 × 10^12 | 10^12 | 1 TB |
| 2^50 | ~1.1 × 10^15 | 10^15 | 1 PB |

| Quantity | Value |
| --- | --- |
| 1 char (ASCII / UTF-8 Latin) | 1 byte |
| UUID | 16 bytes binary (36 chars as text) |
| Int / BIGINT | 4 / 8 bytes |
| Unix timestamp | 4-8 bytes |
| Typical tweet / short text row | ~100-300 bytes |
| Typical JSON API response | 1-10 KB |
| Photo (compressed) | ~200 KB-3 MB |
| 1 min video 1080p | ~50-150 MB (bitrate dependent) |
| Seconds/day, /month, /year | 86,400 / ~2.6M / ~31.5M |
| 1 billion bytes | 1 GB |

**Quick QPS conversion:** `requests/day ÷ 100,000 ≈ average QPS` (since 86,400 ≈ 10^5).
- 1M/day ≈ 10 QPS, 100M/day ≈ 1,000 QPS, 1B/day ≈ 10,000 QPS.

## 3. Typical Throughput per Component

Ballpark single-node figures. Real numbers depend on hardware, payload size and configuration.

| Component | Typical capacity (single node) | Notes |
| --- | --- | --- |
| Redis | ~100k ops/sec (up to ~1M with pipelining) | Single-threaded command execution; latency < 1 ms |
| Memcached | ~100k-1M ops/sec | Multi-threaded |
| PostgreSQL / MySQL | ~1k-10k+ write TPS, ~10k-50k simple read QPS | Index and row-size dependent; scale reads with replicas |
| DynamoDB partition | 1,000 WCU / 3,000 RCU, 10 GB per partition | See [DynamoDB](../databases/dynamodb.md) |
| Cassandra | ~10k-50k writes/sec per node | Write-optimised LSM tree |
| Kafka broker | ~100s of MB/s; ~100k-1M msgs/sec per broker | Partition = unit of parallelism |
| RabbitMQ | ~10k-50k msgs/sec per node | |
| SQS standard | Effectively unlimited; FIFO ~300 msg/s (3,000 with batching) | Managed |
| Nginx (static / proxy) | ~10k-50k+ req/s per core-ish; 10k+ concurrent connections trivially | Epoll event loop |
| App server (typical REST service) | ~1k-5k RPS per instance | CPU-bound by business logic |
| Elasticsearch node | ~1k-5k queries/sec; shard ≈ 10-50 GB | |
| 1 Gbps NIC | ~125 MB/s theoretical | 10 Gbps → ~1.25 GB/s |
| WebSocket server | ~10k-100k+ concurrent connections | Memory and FD limits matter |

**Rule of thumb:** one machine does thousands of QPS, not millions. If your estimate is < 1k QPS, you rarely need to shard. Over ~10k write QPS, start talking sharding/partitioning.

## 4. Availability Nines

| Availability | Downtime / year | Downtime / month | Downtime / day |
| --- | --- | --- | --- |
| 90% (1 nine) | 36.5 days | ~73 h | 2.4 h |
| 99% (2 nines) | 3.65 days | ~7.3 h | 14.4 min |
| 99.9% (3 nines) | 8.76 h | ~43.8 min | 1.44 min |
| 99.95% | 4.38 h | ~21.9 min | 43 s |
| 99.99% (4 nines) | 52.6 min | ~4.4 min | 8.6 s |
| 99.999% (5 nines) | 5.26 min | ~26 s | 0.86 s |

- **Serial dependencies multiply:** 3 services at 99.9% each → ~99.7% overall.
- **Redundant (parallel) components improve it:** two independent replicas at 99.9% → 1 − (0.001)² = 99.9999% (in theory, ignoring correlated failures).
- Each extra nine costs roughly **10x** more in engineering and infra.

## Interview Gotchas

- **"How many QPS is that?"** Divide by 10^5, then multiply by a **peak factor of 2-3x** (see [back-of-envelope](back-of-envelope-estimation.md)).
- **Mixing up bits and bytes.** Network is quoted in bits (Gbps), storage in bytes. Divide by 8.
- **Using HDD seek numbers for SSD.** SSD random reads are ~50-100x faster than HDD seeks.
- **"Is Redis fast enough?"** ~100k ops/s per node, so a hot key or a single shard becomes the bottleneck before the node does.
- **Forgetting cross-region latency** in multi-region designs: a synchronous cross-region write costs 100+ ms, so use async replication or region-local writes.
- **Claiming five nines casually.** It's ~5 min/year, which is hard to defend with a single region and a single database.
- **Fan-out math:** 1 user request → 10 serial downstream calls at 5 ms = 50 ms before any business logic.

## Related

- [Back-of-envelope estimation](back-of-envelope-estimation.md)
- [Choosing DB, cache, queue](choosing-db-cache-queue.md)
- [Latency & concurrency](../fundamentals/latency-concurrency.md)
- [Caching](../fundamentals/caching.md)
- [Networking](../fundamentals/networking.md)
- [DynamoDB limits](../databases/dynamodb.md)
