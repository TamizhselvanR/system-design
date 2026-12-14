# ⚡ Amazon DynamoDB Cheat Sheet

## TL;DR

- Managed key-value / document store; the **partition key is hashed** (128-bit space) to pick a physical partition, the sort key orders items inside it.
- Partitions **split automatically** at **10 GB** storage or **1,000 WCU / 3,000 RCU** per partition, with no downtime.
- Avoid hot partitions with high-cardinality, evenly distributed keys.
- Built in: native **TTL** (epoch `expires_at` attribute) for auto-purging sessions/carts.

A concise, high-yield reference for DynamoDB architecture, partition mechanics, and scaling.

**Contents**

- [1. Core Architecture & Concepts](#1-core-architecture--concepts)
- [2. Partition Key Hashing & Request Routing](#2-partition-key-hashing--request-routing)
- [3. Automatic Partition Splitting](#3-automatic-partition-splitting)
- [4. Scaling Progression Table](#4-scaling-progression-table)
- [5. Preventing Hot Partitions](#5-preventing-hot-partitions)
- [6. Built-In Features & Optimizations](#6-built-in-features--optimizations)

---

## 1. Core Architecture & Concepts

* **Model:** Managed Distributed Key-Value and Document Store.
* **Key Terminology:**
  * **Partition Key (PK):** Internal hash input determining physical partition placement.
  * **Sort Key (SK):** Organizes and sorts items physically within a partition.
  * **Primary Key:** Simple (`PK` only) or Composite (`PK` + `SK`).
* **Hard Limits:**
  * Max Item Size: **400 KB**.
  * Max Single-Partition Storage: **10 GB**.
  * Max Single-Partition Throughput: **1,000 WCU** (1 KB/sec write) and **3,000 RCU** (4 KB/sec read).

---

## 2. Partition Key Hashing & Request Routing

1. **Client Request:** `PUT /item { user_id: "user_8912", data: [...] }`
2. **Deterministic Hashing:** 
   $$\text{MD5}(\text{"user\_8912"}) \rightarrow \text{128-bit integer } [0 \text{ to } 2^{128} - 1]$$
   * **Deterministic:** Same `PK` always returns the exact same hash value.
   * **Uniform Distribution:** Cryptographic hashing scatters keys evenly across the whole hash ring with zero clustering.
3. **Routing Table Lookup:**
   * Stateless **Request Routers** check their in-memory partition map.
   * Finds the physical partition responsible for that hash range.
4. **Direct Execution:** Request routed directly to the storage node. **P99 Latency: 2–5 ms**.

---

## 3. Automatic Partition Splitting

DynamoDB splits physical partitions automatically when **either** ceiling is reached:
* **Storage Trigger:** Partition reaches **10 GB** $\rightarrow$ Splits into two 5 GB partitions.
* **Throughput Trigger:** Partition exceeds **1,000 WCU** or **3,000 RCU** $\rightarrow$ Splits in half to double throughput.

```
Initial:      [------------------------- Partition 1: [0 to 2^128 - 1] -------------------------]
                                                   │ (Split)
                                                   ▼
After Split:  [----- Partition 1A: [0 to 2^127 - 1] -----][--- Partition 1B: [2^127 to 2^128 - 1] ---]
```
* **Zero Downtime:** Splits occur online in the background without blocking client reads/writes.
* **Only the full partition splits.** The rest are untouched, and the key range always stays fully covered:
  ```
  Before:  P1: 0-250 (6 GB)    P2: 251-500 (10 GB, limit hit)
  After:   P1: 0-250 (6 GB)    P3: 251-375    P4: 376-500      (P2 retired)
  ```
* **A single hot key is not reliably fixed by splitting.** On tables with a sort key and no LSI, DynamoDB can sometimes split one partition key's items by sort-key range, but a single item (same `PK` + `SK`) never splits, and an LSI caps the item collection at 10 GB. Don't rely on it for a celebrity-scale key (see section 5).

---

## 4. Scaling Progression Table

| User Scale | Total Data (3 KB / item) | Writes/sec | Partitions | Splitting Driver |
| :--- | :--- | :--- | :--- | :--- |
| **100** | 300 KB | < 5 | **1** | Baseline allocation. |
| **100,000** | 300 MB | ~150 | **1** | Far below 10 GB & 1,000 WCU limits. |
| **1,000,000** | 3 GB | 1,800 | **2 – 4** | **Throughput Limit:** Exceeded 1,000 WCU. |
| **10,000,000** | 30 GB | 25,000 | **32** | **Both Limits:** Storage ($> 10\text{ GB}$) & Writes ($> 1\text{k WCU}$). |

---

## 5. Preventing Hot Partitions

* **The Law of Large Numbers:** Because hashing maps random keys evenly, distributing millions of keys across 32 partitions results in virtually identical data volume and traffic per node.
* **Avoiding Hot Keys:**
  * High-cardinality keys (`user_id`, `device_id`) distribute perfectly.
  * Low-cardinality keys (`status`, `date`, `category`) cause severe hot partitions.
* **Write Sharding (Salting):** A single hot key can hit the ~1,000 WCU / ~3,000 RCU per-partition ceiling, and splitting can't be relied on to divide it. Append a suffix to spread it across N partitions.
  ```
  Hot:      PK = "product_42"                       -> one partition takes every write
  Salted:   PK = "product_42#0" ... "product_42#9"  -> 10 keys, ~10 partitions
  ```
  * **Pick N:** peak writes / ~1,000 WCU, plus headroom (5,000 writes/s -> N = 10).
  * **Random suffix:** best write spread, but reads must query all N keys and merge (scatter-gather). Fits counters and event logs.
  * **Calculated suffix** (`hash(order_id) % N`): one item read hits exactly one key. Listing everything for the key still needs all N.
  * **Shard only the hot keys:** keep a small registry (config table or cache) of hot keys and their N. Writers and readers check it. Hot key -> suffix; everything else -> plain key. Normal keys pay no read penalty.
    * When a key turns hot, old data sits under the plain key, so reads check the plain key plus the suffixed ones until it is migrated.
    * Changing N later has the same problem: old items live under the old suffixes.
* **Write sharding vs read replicas (don't mix them up):**

  | | Write sharding | Read replicas of the key |
  | :--- | :--- | :--- |
  | Fixes | Hot **writes** | Hot **reads** |
  | Item stored under | **One** suffix (`key#3`) | **Every** suffix (`key#0`..`key#N-1`) |
  | Read the whole key | Query all N + merge (scatter-gather) | Query **one** random suffix (copies are identical) |
  | Write cost | Normal | N times higher |
  | Example | Counters, event logs | Celebrity timeline (see [use-cases](../use-cases.md#hot-keys-the-celebrity-timeline)) |

  * Reading hot data? Cache first; use read replicas only if the cache isn't enough.
* **Other fixes:**
  * Hot reads: cache in front (DAX / Redis).
  * Counters: sharded counters summed on read, or batch increments in a queue and flush.
  * Write bursts: buffer through SQS / Kinesis.
  * Best fix is a better key: high-cardinality, or a composite such as `2026-11-03#7` instead of just the date.

---

## 6. Built-In Features & Optimizations

* **Native TTL (Time-To-Live):** Define an epoch timestamp attribute (`expires_at`). DynamoDB automatically purges expired records in the background with **zero consumed WCU and zero impact on read/write latency**.
* **Global Secondary Indexes (GSI):** Independent partition key and sort key. Asynchronous replication, scales its own throughput.
  * **Why you need one:** a table keyed by `trip_id` can't answer "list my rides" (no `trip_id` to start from); the fallback is a full `Scan`. A GSI (`PK = rider_id`, `SK = start_time`) turns it into one single-partition query, newest first.
  * **Projection** = which attributes are copied into the index:

    | Type | Index stores | Use when |
    | :--- | :--- | :--- |
    | `KEYS_ONLY` | Index keys + base-table keys | You'll `BatchGetItem` the details anyway |
    | `INCLUDE [..]` | Keys + the attributes you name | List screens (fare, pickup, drop, status): one call, no base-table read |
    | `ALL` | Full copy of every attribute | Rarely; index is as big as the table |

    Projection can't be changed after creation (create a new GSI, drop the old one).
  * **Cost of an index:**
    * Stored on **SSD, not RAM**, in its own partitions (same 10 GB / throughput splitting). SQL indexes are also on disk; RAM only caches hot pages.
    * **Storage** is billed per GB: items x (projected bytes + ~100 B overhead). `ALL` on 1 KB items ~ doubles storage.
    * **Write amplification:** each base-table write that touches indexed or projected attributes also writes to every GSI and consumes WCU there. An under-provisioned GSI throttles the base table.
    * **Eventually consistent:** a just-written item can take a moment to appear in the index.
    * Heavy keys (fleet or business accounts) can make a GSI key hot; bucket it (`rider_id#2026-11`).
* **DynamoDB Streams:** Change Data Capture (CDC) stream capturing item-level modifications in real time for event-driven workers.

## Related

- [Sharding & hot partitions](../fundamentals/sharding-partitioning.md)
- [Consistent hashing](../fundamentals/consistent-hashing.md)
- [Choosing a DB, cache, queue](../quick-reference/choosing-db-cache-queue.md)
- [Product use-case matrix](../use-cases.md)
