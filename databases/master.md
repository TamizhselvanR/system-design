# 🗄️ Database Master Selection Matrix & Architectural Framework

## TL;DR

- Money, orders, strict relations → **SQL** (ACID, FKs, `FOR UPDATE`).
- Key-value lookups, carts/sessions with TTL, huge catalogs → **NoSQL (DynamoDB)**.
- Full-text search and autocomplete → **Elasticsearch**, fed from the primary DB.
- **ACID** (SQL) vs **BASE** (NoSQL) trade strong consistency for scale and availability.
- Sharding strategies: range, hash, directory. The 4-question framework at the bottom is a quick way to answer "which DB and why".

A concise, high-yield reference guide for choosing between **SQL (PostgreSQL / MySQL)** and **NoSQL (Amazon DynamoDB)** in system design interviews.

**Contents**

- [1. Quick Navigation to Specialized Cheat Sheets](#1-quick-navigation-to-specialized-cheat-sheets)
- [2. Core Workload-to-Database Decision Matrix](#2-core-workload-to-database-decision-matrix)
- [3. SQL vs. NoSQL (DynamoDB): Core Guarantees](#3-sql-vs-nosql-dynamodb-core-guarantees)
- [4. Distributed Sharding Strategies (How Nodes Partition Data)](#4-distributed-sharding-strategies-how-nodes-partition-data)
- [5. The 4-Question Decision Framework for Interviews](#5-the-4-question-decision-framework-for-interviews)

---

## 1. Quick Navigation to Specialized Cheat Sheets

* **[Relational Databases (SQL)](sql.md):** PostgreSQL & MySQL architecture, ACID, MVCC, locking, and sharding.
* **[SQL Examples & Practical DDL/DML](sql-examples.md):** Schema design, EXPLAIN ANALYZE, indexing, and DDL/DML patterns.
* **[Amazon DynamoDB (NoSQL)](dynamodb.md):** Partition keys, 10 GB/1k WCU limits, 128-bit uniform hashing, and TTL.
* **[Elasticsearch (Search)](elasticsearch.md):** Inverted index, Lucene segment immutability, BM25 scoring, text vs keyword.
* **[Product Use Cases Matrix](../use-cases.md):** Full lookup table of 15+ canonical system design problems and their database choices.

---

## 2. Core Workload-to-Database Decision Matrix

| Workload / Data Domain | Recommended Database | Architectural Rationale |
| :--- | :--- | :--- |
| **Financial Ledger, Orders, Billing** | **SQL (PostgreSQL / MySQL)** | Strict ACID guarantees, foreign keys, row-level locking (`FOR UPDATE`) to prevent overselling. |
| **User Sessions, Carts, Ephemeral State** | **NoSQL (DynamoDB)** | Single-key lookup by `user_id`, native 30-day TTL auto-cleanup, zero lock contention. |
| **High-Scale Product Catalog / Entities** | **NoSQL (DynamoDB)** | Single-hop read (`PK = id`), dynamic attributes per category, scales to billions of records. |
| **Full-Text Search & Autocomplete** | **Search Engine (Elasticsearch)** | Inverted index, tokenization, typo-tolerant fuzzy matching, BM25 relevance ranking. |
| **Hot Caching & Rate Limiting** | **In-Memory (Redis)** | Sub-millisecond latency, atomic counters, temporary distributed locks (`Redlock`). |
| **High-Volume Telemetry & Time Series** | **NoSQL (DynamoDB / Cassandra)** | Fast append-only writes (`PK = device_id`, `SK = timestamp`), linear horizontal scale. |

---

## 3. SQL vs. NoSQL (DynamoDB): Core Guarantees

| Dimension | SQL (PostgreSQL / MySQL) | NoSQL (Amazon DynamoDB) |
| :--- | :--- | :--- |
| **Data Model** | Structured tables, fixed schema, foreign keys. | Key-Value / Wide-Column documents, flexible schema. |
| **Scaling** | **Vertical** (scale up RAM/CPU); horizontal sharding is complex. | **Horizontal** (scales partitions automatically by storage/throughput). |
| **Query Pattern** | Complex queries: `JOIN`, `GROUP BY`, multi-column `WHERE`. | Strict key lookups: `PK` (exact) + optional `SK` (range query). |
| **Data Safety** | **ACID:** Strict consistency, isolation, durability. | **BASE:** Eventually consistent by default (strongly consistent selectable). |
| **Best Suited For** | Financial transactions, complex relationships, audit trails. | High write velocity, massive data scale, simple key-based access. |

### ACID vs. BASE in 30 Seconds
* **ACID (SQL):**
  * **Atomicity:** All statements commit or all rollback.
  * **Consistency:** Strict schema rules and constraints.
  * **Isolation:** Concurrent writes isolated via MVCC / row locks.
  * **Durability:** Committed data persisted to disk via WAL.
* **BASE (NoSQL - DynamoDB):**
  * **Basically Available:** Storage nodes always respond.
  * **Soft State:** Data copies sync across storage replicas asynchronously.
  * **Eventual Consistency:** Replicas converge within milliseconds; strongly consistent reads selectable if needed.

---

## 4. Distributed Sharding Strategies (How Nodes Partition Data)

- **Range-based:** efficient range scans, but sequential IDs create hotspots.
- **Hash-based:** uniform distribution, but range queries become scatter-gather.
- **Directory-based:** flexible and movable, but the lookup service is a bottleneck / SPOF.

Full comparison, shard-key selection, hot partitions and resharding: [Sharding & Partitioning](../fundamentals/sharding-partitioning.md). SQL-specific patterns (tenant sharding, composite IDs): [SQL, section 4](sql.md#4-sharding--partitioning-strategies).

---

## 5. The 4-Question Decision Framework for Interviews

When an interviewer asks: *"Which database would you choose for this component, and why?"* Walk through these 4 checks:

1. **Does the component handle money, orders, or strict relational graphs?**  
   $\rightarrow$ **YES:** Choose **SQL (PostgreSQL)** (ACID, row locking, foreign keys).
2. **Is the workload high-throughput key-value lookups (by `user_id` or `id`)?**  
   $\rightarrow$ **YES:** Choose **NoSQL (DynamoDB)** (Single-digit millisecond latency, auto-scaling).
3. **Does data naturally expire after a certain time (e.g., carts, sessions, logs)?**  
   $\rightarrow$ **YES:** Choose **NoSQL (DynamoDB)** (Native TTL auto-purges without CPU or write costs).
4. **Does the user need typo-tolerant full-text search or autocomplete?**  
   $\rightarrow$ **YES:** Pair the primary DB with a dedicated search engine (**Elasticsearch** via CDC).

## Related

- [Choosing a DB, cache, queue (decision trees)](../quick-reference/choosing-db-cache-queue.md)
- [Replication & consistency](../fundamentals/replication-consistency.md)
- [Sharding & partitioning](../fundamentals/sharding-partitioning.md)
