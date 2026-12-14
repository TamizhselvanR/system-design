# 🧩 Sharding & Partitioning Cheat Sheet

## TL;DR

| Rule | Detail |
| --- | --- |
| Shard only when needed | One node handles ~TBs and ~10k QPS; first try indexes, replicas, caching |
| Hash sharding | Even load, bad range scans |
| Range sharding | Good range scans, risk of hot partitions (e.g. timestamp keys) |
| Good shard key | High cardinality, even access, matches the main query filter |
| Hot key fix | Salt/suffix the key, split, or cache |
| Cross-shard joins/transactions | Avoid by design (denormalise, co-locate by key) |
| Resharding | Painful; use consistent hashing or many logical shards from day one |

## Contents
1. [Partitioning vs sharding](#1-partitioning-vs-sharding)
2. [Strategies](#2-strategies)
3. [Shard key selection](#3-shard-key-selection)
4. [Hot partitions](#4-hot-partitions)
5. [Resharding](#5-resharding)
6. [Cross-shard queries](#6-cross-shard-queries-and-joins)
7. [Per-database examples](#7-per-database-examples)
8. [Interview Gotchas](#interview-gotchas)
9. [Related](#related)

## 1. Partitioning vs Sharding

| Term | Meaning |
| --- | --- |
| **Partitioning** | Splitting a table into pieces (often within one server) |
| **Sharding** | Partitioning spread across **multiple servers**, each owning a subset |
| **Vertical** | Split by columns/tables/services (users DB vs orders DB) |
| **Horizontal** | Split rows by a key across nodes (what people usually mean by sharding) |

## 2. Strategies

| Strategy | How | Pros | Cons | Use for |
| --- | --- | --- | --- | --- |
| **Hash** | `shard = hash(key) % N` (or consistent hash) | Even distribution | Range queries scatter; `% N` reshuffles almost everything when N changes | User/order ids, KV stores |
| **Range** | Key ranges per shard (A-F, ids 1-1M) | Efficient range scans, easy to split | Hot spots on sequential keys (timestamps, auto-increment) | Time-bucketed data, ordered scans |
| **Directory / lookup** | Lookup table maps key → shard | Flexible, move tenants individually | Lookup is a SPOF/bottleneck, must be cached and replicated | Multi-tenant SaaS, big-tenant isolation |
| **Geo** | Shard by region/country | Low latency, data residency (GDPR) | Uneven load, cross-region users | Regional apps, compliance |
| **Composite** | Partition key + range within it (`user_id`, `timestamp`) | Even spread and ordered access per key | Needs access patterns known up front | DynamoDB, Cassandra |

Prefer hash on a high-cardinality key unless you need range scans. See [Consistent hashing](consistent-hashing.md) for avoiding the `% N` reshuffle.

## 3. Shard Key Selection

| Rule | Why |
| --- | --- |
| **High cardinality** | Few distinct values (country, status) means few shards used |
| **Even access, not just even storage** | A celebrity user can overload one shard |
| **Matches the dominant query** | Queries including the key hit one shard; others fan out to all |
| **Immutable** | Changing the key means moving the row |
| **Not monotonic** (timestamp, auto-increment) with range sharding | All new writes land on the last shard |
| **Co-locate related data** | Same key for orders and order_items avoids cross-shard joins |

| System | Good key | Bad key |
| --- | --- | --- |
| Chat | `conversation_id` | `created_at` |
| E-commerce orders | `user_id` or `order_id` | `status` |
| URL shortener | `short_code` (hash) | `created_at` |
| Multi-tenant SaaS | `tenant_id` (watch huge tenants) | `plan_type` |

## 4. Hot Partitions

| Cause | Fix |
| --- | --- |
| Celebrity / viral key | Cache it, replicate the hot key, or **salt**: `key#0..key#9` and scatter-gather on read |
| Sequential keys | Hash prefix or use hash sharding |
| Time-based writes always to "now" | Composite key (`device_id`, `ts`) or bucket by `hash % k` plus time |
| Large tenant | Move to a dedicated shard (directory-based) |
| Uneven load from skewed hash | More virtual nodes / more logical shards than physical |

Detect via per-shard QPS, latency and storage dashboards, and alert on skew (max/avg > ~2x).

## 5. Resharding

| Approach | How | Notes |
| --- | --- | --- |
| **Many logical shards** | Create e.g. 1024 logical shards mapped to a few physical nodes; move whole logical shards | Simplest, used widely. Pick the count up front |
| **Consistent hashing** | Adding a node moves only ~1/N of keys | See [consistent hashing](consistent-hashing.md) |
| **Split ranges** | Split a hot range in two (HBase, Bigtable, Spanner, DynamoDB automatic splits) | Automatic in managed systems |
| **Double-write migration** | Dual-write old + new, backfill, verify, cut over reads, stop old | Safest for live systems; needs idempotent writes |

Online migration outline: dual-write → backfill → compare → switch reads → stop old writes → delete.

## 6. Cross-Shard Queries and Joins

| Problem | Options |
| --- | --- |
| Query without shard key | Scatter-gather to all shards, merge (slow, tail latency = slowest shard) |
| Join across shards | Denormalise, co-locate on same key, or join in the application |
| Global secondary index | Local index (scatter-gather) vs global index (separate partitioned index, eventually consistent), as in DynamoDB GSI |
| Cross-shard transaction | Avoid. Else use saga or 2PC ([idempotency & distributed transactions](idempotency-distributed-transactions.md)) |
| Global uniqueness / auto-increment IDs | Snowflake-style IDs, UUIDv7/ULID, or per-shard id ranges |
| Aggregations | Pre-compute counters, or ship data to an analytics store |

## 7. Per-Database Examples

| Database | Sharding model | Key points |
| --- | --- | --- |
| **PostgreSQL** | No built-in cross-node sharding; declarative partitioning on one node; shard via Citus, application-level routing or Vitess-like proxies (for MySQL) | Partition by range/hash/list; keep partitions to tens of GB-ish for pruning; use read replicas first |
| **DynamoDB** | Automatic hash partitioning on the **partition key**; sort key orders within a partition | ~10 GB and 3,000 RCU / 1,000 WCU per partition; adaptive capacity helps hot keys but a single key is still limited. See [DynamoDB](../databases/dynamodb.md) |
| **Cassandra** | Consistent hash ring on the **partition key**, vnodes, clustering columns sort within partition | Keep partitions bounded (commonly < 100 MB); bucket time-series (`sensor_id, day`) |
| **Elasticsearch** | Index split into **primary shards** (fixed at creation), each with replicas; routing by `_id` hash | Shard ≈ 10-50 GB; too many small shards wastes memory; changing primary shard count needs reindex/split. See [Elasticsearch](../databases/elasticsearch.md) |
| **MongoDB** | Hashed or ranged shard key via mongos router and config servers | Choose key carefully; monotonic keys cause hot chunks |

## Interview Gotchas

- **"When do you shard?"** After exhausting indexing, caching, read replicas and vertical scaling, or when storage/write QPS exceeds one node. Quote numbers.
- **"Why not `hash(key) % N`?"** Changing N remaps nearly all keys. Use consistent hashing or logical shards.
- **"What shard key for X?"** Name the dominant query, then cardinality and skew.
- **"How do you handle a celebrity user?"** Key salting, caching, or a dedicated shard.
- **"How do you join across shards?"** Avoid it: denormalise, co-locate, or move the join to the app layer or an analytics store.
- **Sharding by timestamp** is the classic hot-partition trap.
- **"How do you get unique IDs across shards?"** Snowflake (timestamp + machine + sequence) or UUIDv7.
- **Rebalancing under load:** move small logical shards, throttle, and keep reads on the old shard until verified.

## Related

- [Consistent hashing](consistent-hashing.md)
- [Replication & consistency](replication-consistency.md)
- [Idempotency & distributed transactions](idempotency-distributed-transactions.md)
- [DynamoDB](../databases/dynamodb.md) · [Elasticsearch](../databases/elasticsearch.md) · [SQL](../databases/sql.md)
- [Choosing DB, cache, queue](../quick-reference/choosing-db-cache-queue.md)
