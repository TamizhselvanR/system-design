# 🧭 Choosing a Database, Cache, Queue & Consistency Model

## TL;DR

| Need | Default pick |
| --- | --- |
| Transactions, joins, money | **PostgreSQL / MySQL** |
| Single-key lookup at huge scale | **DynamoDB / key-value** |
| Flexible nested documents | **MongoDB / document** |
| Massive write throughput, time-ordered | **Cassandra / wide-column** |
| Relationship traversal | **Graph (Neo4j)** |
| Full-text, fuzzy, facets | **Elasticsearch** |
| Metrics / telemetry | **Time-series (Timescale, InfluxDB, Prometheus)** |
| Hot reads | **Redis, cache-aside** |
| Background jobs, no replay | **SQS / RabbitMQ** |
| Event log, replay, fan-out at scale | **Kafka** |
| Default consistency | **Strong for money/inventory, eventual for feeds/counters** |

## Contents
1. [Which database](#1-which-database)
2. [Which cache strategy](#2-which-cache-strategy)
3. [Which queue / stream](#3-which-queue--stream)
4. [Which consistency model](#4-which-consistency-model)
5. [Interview Gotchas](#interview-gotchas)
6. [Related](#related)

## 1. Which Database

```mermaid
flowchart TD
    A["Start: what is the access pattern?"] --> B{"Need ACID transactions<br/>or multi-table joins?"}
    B -- Yes --> SQL["SQL: Postgres / MySQL"]
    B -- No --> C{"Text search, fuzzy match,<br/>relevance ranking?"}
    C -- Yes --> ES["Search: Elasticsearch"]
    C -- No --> D{"Graph traversal<br/>(friends of friends)?"}
    D -- Yes --> G["Graph: Neo4j"]
    D -- No --> E{"Mostly time-stamped<br/>append-only metrics?"}
    E -- Yes --> TS["Time-series: Timescale / InfluxDB"]
    E -- No --> F{"Write volume above<br/>one node's capacity?"}
    F -- Yes --> H{"Query by key only<br/>or by partition + range?"}
    H -- "Key only" --> KV["Key-value: DynamoDB"]
    H -- "Partition + range" --> WC["Wide-column: Cassandra / DynamoDB"]
    F -- No --> I{"Flexible, nested,<br/>evolving schema?"}
    I -- Yes --> DOC["Document: MongoDB"]
    I -- No --> SQL
```

| Pick | When | Avoid when |
| --- | --- | --- |
| **SQL** | Relations, constraints, transactions, ad-hoc queries; up to ~TBs on one node with replicas | You need >10k sustained write QPS with no clear shard key |
| **Key-value (DynamoDB, Redis)** | Lookup by id, sessions, carts, known access patterns | You need ad-hoc queries or joins |
| **Document (MongoDB)** | Variable-shaped records read as a whole (catalog, profiles) | Heavy cross-document transactions |
| **Wide-column (Cassandra)** | Heavy writes, time-series-ish, partition + clustering key queries, multi-region | Ad-hoc queries, strong consistency needs |
| **Graph** | Multi-hop relationships (recommendations, fraud rings) | Simple one-hop relations (just use SQL) |
| **Search (Elasticsearch)** | Full-text, autocomplete, facets, log analytics | Source of truth (treat as a derived index) |
| **Time-series** | Metrics, IoT, high-ingest with retention/downsampling | General OLTP |

Design tip: **polyglot persistence** is normal. Keep one system of record and feed derived stores (search, cache, analytics) via CDC or events.

## 2. Which Cache Strategy

```mermaid
flowchart TD
    A["Read-heavy data?"] -- No --> N["Skip cache or use write-behind for write spikes"]
    A -- Yes --> B{"Stale data acceptable<br/>for seconds-minutes?"}
    B -- Yes --> CA["Cache-aside + TTL + jitter"]
    B -- No --> C{"Can writes go<br/>through the cache?"}
    C -- Yes --> WT["Write-through"]
    C -- No --> INV["Cache-aside + explicit invalidation on write"]
    CA --> D{"Very hot keys?"}
    D -- Yes --> L["Add local in-process cache + request coalescing"]
```

| Strategy | Pick when | Watch out |
| --- | --- | --- |
| **Cache-aside** | Default for read-heavy, tolerates staleness | Stampede, stale reads |
| **Write-through** | Reads must see latest write | Write latency, cache churn |
| **Write-behind** | Bursty writes, metrics, counters | Data loss if cache dies before flush |
| **Read-through** | Cache library owns loading logic | Same as cache-aside, less control |
| **CDN / edge** | Static or public, cacheable responses | Invalidation, personalised content |
| **Local in-process** | Tiny, ultra-hot, read-mostly config | Per-instance inconsistency |

Details: [Caching](../fundamentals/caching.md).

## 3. Which Queue / Stream

```mermaid
flowchart TD
    A["Do consumers need to replay<br/>or have multiple independent readers?"] -- Yes --> K["Kafka (log, retention, consumer groups)"]
    A -- No --> B{"Complex routing<br/>(topic/header exchanges, priorities)?"}
    B -- Yes --> R["RabbitMQ"]
    B -- No --> C{"Want zero ops on AWS?"}
    C -- Yes --> S["SQS (+ SNS for fan-out)"]
    C -- No --> D{"On GCP, serverless pub/sub?"}
    D -- Yes --> P["Google Pub/Sub"]
    D -- No --> R
```

| Pick | When | Trade-off |
| --- | --- | --- |
| **SQS** | Simple work queue, zero ops, Lambda triggers | No replay, no ordering unless FIFO (lower throughput) |
| **SNS + SQS** | Fan-out to several independent queues | Two services to manage |
| **RabbitMQ** | Flexible routing, task queues with priorities, low-latency push | Throughput ceiling, cluster ops |
| **Kafka** | Event streaming, replay, ordering per partition, very high throughput, CDC | Ops heavy (or pay for managed), partition planning |
| **Pub/Sub (GCP)** | Managed global messaging on GCP | Cloud lock-in, limited ordering |

Ordering: Kafka guarantees order **per partition** only, so choose the partition key (e.g. `user_id`) accordingly. Details: [Message queues](../fundamentals/message-queues.md).

## 4. Which Consistency Model

| Model | Guarantee | Pick for |
| --- | --- | --- |
| **Strong / linearizable** | Every read sees the latest committed write | Payments, inventory, seat booking, unique constraints |
| **Read-your-writes / session** | A client sees its own writes | Profile edits, posting then viewing |
| **Causal** | Cause precedes effect everywhere | Comments, chat threads |
| **Eventual** | Replicas converge given time | Feeds, like counts, analytics, caches |

| Question | Answer |
| --- | --- |
| Would stale data lose money or violate an invariant? | Strong consistency, single leader / transactions |
| Is availability more important than freshness? | Eventual, AP system |
| Multi-region active-active? | Eventual or conflict resolution (CRDTs, last-write-wins) |

Deeper treatment: [Replication & consistency](../fundamentals/replication-consistency.md).

## Interview Gotchas

- **"Why not just use NoSQL for scale?"** Most apps fit one Postgres with replicas for years; pick NoSQL for a *specific* access pattern or scale need, not by default.
- **Treating Elasticsearch as the primary DB.** Say "derived index, rebuilt from the source of truth".
- **Choosing Kafka for a simple job queue.** SQS/RabbitMQ is simpler; justify Kafka with replay, fan-out or throughput.
- **Ignoring the shard key** when choosing DynamoDB/Cassandra: hot partitions kill the design.
- **Cache without an invalidation story.** Always state TTL plus how writes update or evict.
- **"Exactly-once?"** Say at-least-once delivery plus idempotent consumers (see [idempotency](../fundamentals/idempotency-distributed-transactions.md)).
- **Saying "eventual consistency" without bounding it.** Quote the expected lag (ms to seconds) and who is affected.

## Related

- [Database master matrix](../databases/master.md)
- [SQL](../databases/sql.md) · [DynamoDB](../databases/dynamodb.md) · [Elasticsearch](../databases/elasticsearch.md)
- [Caching](../fundamentals/caching.md)
- [Message queues](../fundamentals/message-queues.md)
- [Sharding & partitioning](../fundamentals/sharding-partitioning.md)
- [Replication & consistency](../fundamentals/replication-consistency.md)
- [Use cases](../use-cases.md)
