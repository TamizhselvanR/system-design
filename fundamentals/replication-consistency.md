# 🔁 Replication & Consistency Cheat Sheet

## TL;DR

| Topic | One-liner |
| --- | --- |
| Single-leader | Default. Writes to leader, reads from followers (may be stale) |
| Multi-leader | Multi-region writes; needs conflict resolution |
| Leaderless | Dynamo-style; quorum reads/writes; tunable consistency |
| Sync vs async | Sync = durable but slower/less available; async = fast but can lose data on failover |
| Quorum | `W + R > N` guarantees read overlaps latest write |
| CAP | During a network **P**artition, choose **C** or **A** |
| PACELC | Else (no partition), choose **L**atency or **C**onsistency |
| Ladder | Linearizable > sequential > causal > read-your-writes > eventual |

## Contents
1. [Replication topologies](#1-replication-topologies)
2. [Sync vs async](#2-sync-vs-async)
3. [Replication lag & read-your-writes](#3-replication-lag--read-your-writes)
4. [Quorum math](#4-quorum-math)
5. [CAP & PACELC](#5-cap--pacelc)
6. [Consistency ladder](#6-consistency-model-ladder)
7. [Interview Gotchas](#interview-gotchas)
8. [Related](#related)

## 1. Replication Topologies

| Topology | Writes go to | Pros | Cons | Examples |
| --- | --- | --- | --- | --- |
| **Leader / follower** | One leader; followers replicate | Simple, no write conflicts, scales reads | Leader is write bottleneck/SPOF until failover | Postgres, MySQL, MongoDB, Redis replication |
| **Multi-leader** | A leader per region/datacenter | Local write latency, tolerates region outage | **Write conflicts**, complex | MySQL group replication, CouchDB, Active-Active setups |
| **Leaderless** | Any replica, client or coordinator fans out | High availability, no failover | Eventual consistency, read repair, conflicts | Cassandra, DynamoDB (internally), Riak |

```mermaid
flowchart LR
    C["Client"] -- write --> L["Leader"]
    L -- replicate --> F1["Follower 1"]
    L -- replicate --> F2["Follower 2"]
    C -. "read (maybe stale)" .-> F1
```

**Failover steps (leader/follower):** detect failure (heartbeat timeout) → elect new leader (most up-to-date replica) → reconfigure clients → old leader rejoins as follower. Risks: **split brain** (two leaders), lost async writes, wrong timeout (too short = flapping).

**Conflict resolution (multi-leader / leaderless):** last-write-wins (loses data, clock skew), vector clocks / version vectors, CRDTs (counters, sets), application-level merge.

## 2. Sync vs Async

| Mode | Behaviour | Durability | Latency | Availability |
| --- | --- | --- | --- | --- |
| **Synchronous** | Leader waits for follower ack before commit | No loss on failover | Higher | A slow/dead follower blocks writes |
| **Asynchronous** | Leader commits, replicates later | Recent writes may be lost on failover | Lowest | High |
| **Semi-sync** | Wait for **1** follower, others async | Good balance | Medium | Good |

Practical default: semi-sync or async with replicas in other AZs. Fully synchronous cross-region replication costs a 50-150 ms round trip per write ([numbers](../quick-reference/latency-and-scale-numbers.md)).

## 3. Replication Lag & Read-Your-Writes

Async followers lag (typically ms, but seconds+ under load).

| Anomaly | Example | Fix |
| --- | --- | --- |
| **Read-your-writes violation** | Post comment, refresh, it's missing | Read own recent writes from leader; sticky session; pass last-write timestamp/LSN and read from a replica that caught up |
| **Monotonic reads violation** | Refresh shows newer, then older data | Pin a user to one replica (hash of user id) |
| **Consistent prefix violation** | See an answer before the question | Causal ordering; same partition for related writes |
| **Stale read after failover** | New leader missing last writes | Semi-sync, or accept and reconcile |

Rule: **reads for money, inventory and "just wrote it" go to the leader**; feeds, search and counters can read replicas.

## 4. Quorum Math

For `N` replicas, write waits for `W` acks, read queries `R` replicas.

| Condition | Meaning |
| --- | --- |
| `W + R > N` | Read set overlaps write set, so a read sees the latest write (given no sloppy quorum) |
| `W = N, R = 1` | Fast reads, writes fail if any node is down |
| `W = 1, R = N` | Fast writes, slow reads |
| `W = R = ⌊N/2⌋ + 1` (majority) | Balanced; tolerates ⌊(N-1)/2⌋ failures |
| `W + R ≤ N` | Possible stale reads (eventual consistency, low latency) |

Example: `N=3, W=2, R=2` → 2+2 > 3 ✔, tolerates 1 node down. Cassandra: `QUORUM` reads+writes. DynamoDB: strongly consistent read vs eventually consistent read.

Caveats: sloppy quorums / hinted handoff weaken the guarantee; clock skew and concurrent writes can still cause anomalies; quorum ≠ linearizability by itself.

Consensus (Raft/Paxos) systems (etcd, ZooKeeper, Spanner) use a majority to elect a leader and commit a log: need `2f+1` nodes to tolerate `f` failures.

## 5. CAP & PACELC

**CAP:** in the presence of a network partition you must choose Consistency (reject some requests) or Availability (serve possibly stale data). Partitions happen, so the real choice is C vs A *during* a partition.

**PACELC:** if **P**artition → choose **A** or **C**; **E**lse (normal operation) → choose **L**atency or **C**onsistency.

| System | During partition | Else | Class |
| --- | --- | --- | --- |
| **DynamoDB** (default), Cassandra, Riak | A | L | PA/EL |
| **MongoDB** (default config) | C | C | PC/EC |
| **Spanner, etcd/ZooKeeper, HBase** | C | C | PC/EC |
| **PNUTS (Yahoo), Cosmos DB (some levels)** | A / C | L | PA/EL, PC/EL |
| **Postgres single leader + sync replica** | C | C | PC/EC |

CAP's "C" is **linearizability**, which is not the same as the "C" in ACID (invariants preserved).

## 6. Consistency Model Ladder

Strongest to weakest:

| Level | Guarantee | Cost | Example use |
| --- | --- | --- | --- |
| **Linearizable (strong)** | Behaves like a single copy; reads see the latest committed write in real-time order | Coordination, latency, lower availability | Locks, leader election, bank balance, unique username |
| **Sequential** | All see the same order, not necessarily real-time | Slightly cheaper | Replicated logs |
| **Causal** | Causally related ops seen in order everywhere | Metadata tracking | Comments/replies, chat |
| **Read-your-writes / session** | Own writes always visible | Routing/stickiness | Profile update |
| **Eventual** | Replicas converge if writes stop | Cheapest, fastest | Likes, view counts, DNS, caches |

Rule: choose the **weakest model that preserves the business invariant**.

## Interview Gotchas

- **"Explain CAP."** Partition tolerance is not optional; during a partition pick consistency (refuse) or availability (serve stale). Then mention PACELC for the normal-case latency trade-off.
- **"Is W+R>N enough for strong consistency?"** It gives read-after-write overlap, but sloppy quorums, concurrent writes and clock skew can still break linearizability.
- **"User posts, refreshes, post is gone. Why?"** Replication lag; read-your-writes fix (read from leader or pin to replica).
- **"How do you avoid split brain?"** Majority quorum / consensus (Raft), fencing tokens, and STONITH.
- **"Multi-region active-active?"** Needs conflict resolution (CRDTs / LWW / per-key home region), or shard ownership by region.
- **"Does async replication lose data?"** Yes, on leader crash any unreplicated writes are lost; mitigate with semi-sync.
- **Using last-write-wins on money** silently drops updates. Use versioning or transactions.
- **Mistaking replication for backup:** a replica faithfully replicates a bad DELETE. Keep point-in-time backups.

## Related

- [Sharding & partitioning](sharding-partitioning.md)
- [Consistent hashing](consistent-hashing.md)
- [Idempotency & distributed transactions](idempotency-distributed-transactions.md)
- [Resilience patterns](resilience-patterns.md)
- [DynamoDB](../databases/dynamodb.md) · [SQL](../databases/sql.md)
- [Choosing DB, cache, queue](../quick-reference/choosing-db-cache-queue.md)
