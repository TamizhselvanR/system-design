# 🐘 Relational Databases (SQL) Cheat Sheet

## TL;DR

- **ACID**: atomicity via WAL/undo logs, isolation via **MVCC** + row locks, durability via `fsync` of the WAL.
- Locks: `FOR UPDATE` (pessimistic), `SKIP LOCKED` (job queues), version-column **optimistic** locking, advisory locks.
- Prevent deadlocks by locking rows in a **canonical sorted order**.
- MVCC: readers never block writers and vice versa.
- PostgreSQL uses one OS process per connection (~2–10 MB each), so put **PgBouncer** in front.
- Sharding: by tenant (single-shard ACID) or by entity (beware scatter-gather).

A concise, high-yield reference for PostgreSQL and MySQL architecture, concurrency, and scaling.

**Contents**

- [1. ACID Guarantees](#1-acid-guarantees)
- [2. Concurrency Control & Row Locking](#2-concurrency-control--row-locking)
- [3. Storage Engine Internals (PostgreSQL & MySQL InnoDB)](#3-storage-engine-internals-postgresql--mysql-innodb)
- [4. Sharding & Partitioning Strategies](#4-sharding--partitioning-strategies)

---

## 1. ACID Guarantees

| Property | Meaning | Internal Mechanism |
| :--- | :--- | :--- |
| **Atomicity** | All statements commit, or all roll back. | **WAL (Write-Ahead Log)** & Undo Logs. |
| **Consistency** | Database strictly obeys schema, constraints, and foreign keys. | Transaction validation rules. |
| **Isolation** | Concurrent transactions don't produce dirty or non-repeatable reads. | **MVCC** (Multi-Version Concurrency Control) & Row Locks. |
| **Durability** | Committed writes survive crashes or power loss. | Flushing WAL/Redo log to disk via `fsync()`. |

---

## 2. Concurrency Control & Row Locking

| Strategy | SQL Syntax | Mechanism | Best Use Case |
| :--- | :--- | :--- | :--- |
| **Pessimistic Lock** | `SELECT ... FOR UPDATE` | Locks target rows immediately; blocks concurrent transactions. | High-contention writes (financial deductions, stock updates). |
| **Skip Locked** | `SELECT ... FOR UPDATE SKIP LOCKED` | Locks available matching rows, skips rows already locked by others. | High-velocity job queues, order picking, ticket allocation. |
| **Optimistic Lock** | `WHERE id = ? AND version = ?` | Reads without lock; updates only if version matches; increments version. | Low-contention updates (user profiles, settings). |
| **Advisory Lock** | `pg_advisory_lock(id)` | Application-defined lock key in database memory; non-row based. | Cluster-wide cron coordination, singleton worker tasks. |

> **Deadlock Prevention Rule:** Always acquire row locks in **canonical sorted order** (e.g., `ORDER BY id ASC` before locking).

---

## 3. Storage Engine Internals (PostgreSQL & MySQL InnoDB)

### MVCC (Multi-Version Concurrency Control)
* **Core Principle:** *"Readers never block writers, and writers never block readers."*
* **PostgreSQL:** An `UPDATE` does not overwrite in place. It appends a new row version with `xmin` (current transaction ID) and sets `xmax` on the old row.
* **MySQL (InnoDB):** Overwrites in place; records previous row states in the **Undo Log** for transaction rollback and point-in-time reads.
* **Table Bloat & Autovacuum (PostgreSQL):** Old row versions become "dead tuples". If `VACUUM` cannot keep up, table pages bloat, increasing disk I/O.

### Connection Pooling (PgBouncer)
* PostgreSQL assigns an entire OS process per client connection (~2–10 MB RAM each).
* 1,000+ unpooled direct connections cause memory exhaustion and high CPU context switching.
* **Solution:** Place a connection pooler (**PgBouncer**) in front of PostgreSQL in **Transaction Pooling** mode to multiplex 10,000 client queries across ~50–100 physical database connections.

---

## 4. Sharding & Partitioning Strategies

> SQL-specific sharding patterns. For strategies (range/hash/directory), shard-key selection, hot partitions and resharding, see [Sharding & Partitioning](../fundamentals/sharding-partitioning.md).

### Pattern A: Multi-Tenant Sharding by Tenant (`shop_id` / `org_id`)
* **How It Works:** All data for a specific merchant or organization lives on the **same physical database shard**.
* **Major Benefit:** Allows single-shard local ACID transactions across multiple tables (e.g., deducting inventory and inserting order in one atomic commit).
* **Isolation:** Traffic spikes from one tenant do not affect other tenant shards.

### Pattern B: Entity Sharding & The Scatter-Gather Trap
* **Sharding by `user_id`:**
  * `WHERE user_id = ?` $\rightarrow$ Routes directly to 1 shard.
  * `WHERE order_id = ?` $\rightarrow$ **Scatter-Gather Trap!** Database router must query every shard because the order location is unknown.
* **Production Solutions:**
  1. **Composite ID:** Embed the shard ID in the primary key:
     $$\text{order\_id} = \text{shard\_04\_timestamp\_seq}$$
  2. **Lookup Table / Secondary Index:** Shard primary table by `hash(order_id)` and maintain a lightweight lookup index for user queries.

## Related

- [SQL examples](sql-examples.md)
- [Sharding & partitioning](../fundamentals/sharding-partitioning.md)
- [Replication & consistency](../fundamentals/replication-consistency.md)
- [Database selection matrix](master.md)
