# Zero-Downtime Migrations

> ← Back to [SQL examples](../sql-examples.md)

## TL;DR

- Make migrations idempotent and small; don't use ORM auto-migrate in production.
- **Expand and contract** for renames: add new column → dual-write → backfill → switch reads → drop old.
- Avoid long locks: constraints via `NOT VALID` + validate later, indexes via `CONCURRENTLY`, set `lock_timeout`.
- Backfill in **batches** with pauses, not one giant `UPDATE`.
- Gotchas: concurrent migration runners, replica lag, hidden references before dropping.

**Contents**

- [The Golden Rules of Migrations](#the-golden-rules-of-migrations)
- [Zero-Downtime Migrations (The Expand & Contract Pattern)](#zero-downtime-migrations-the-expand--contract-pattern)
- [How NOT to Lock Tables (Safe DDL)](#how-not-to-lock-tables-safe-ddl)
- [Adding Indexes Safely](#adding-indexes-safely)
- [Safe Data Migrations (DML)](#safe-data-migrations-dml)
- [What You Missed (Advanced Gotchas)](#what-you-missed-advanced-gotchas)

---

## The Golden Rules of Migrations

Database migrations are version control for your schema. In a production environment, migrations are not just about changing the database; they are about changing the database *while the application is actively reading and writing to it*.

### What to DO

- **Make them Idempotent:** A migration should safely fail or do nothing if it has already been applied (e.g., `CREATE TABLE IF NOT EXISTS`).
- **Keep them Immutable:** Once a migration has been merged to the main branch and deployed, **never** edit it. If you made a mistake, write a new "fix" migration.
- **Separate DDL and DML:** Do not mix schema changes (DDL - `CREATE`, `ALTER`) and data transformations (DML - `UPDATE`, `INSERT`) in the same file. They require different locking strategies and timeout configurations.
- **Test Down Migrations (Rollbacks):** Every "Up" migration must have a perfectly mirrored "Down" migration to undo it.

### What NOT to Do

- **Do not rely on ORM auto-migrations in production:** Tools like Hibernate's `update` or Prisma's `db push` are for local development. Production requires explicit, reviewed, and versioned SQL scripts.
- **Do not deploy migrations and application code simultaneously:** Always deploy the database migration first, ensure the database is stable, and *then* deploy the application code that uses it.

## Zero-Downtime Migrations (The Expand & Contract Pattern)

The biggest mistake junior engineers make is renaming a column or dropping a table in a single step. During a deployment, there is a window where the **old app code** is running against the **new database schema**. If you rename a column, the old app will crash.

To achieve zero downtime, you must use the **Expand and Contract** pattern (also known as Parallel Change).

### Example Scenario: Renaming `status` to `account_status`

```sql
ALTER TABLE CUSTOMERS ADD COLUMN account_status TEXT;
```

**Phase 2: Dual-Write (Application Deploy 1)**

Deploy application code that reads from the old `status` column, but writes to *both* `status` and `account_status`. Backfill historical data in the background.

**Phase 3: Cutover (Application Deploy 2)**

Deploy application code that only reads and writes to the new `account_status` column.

**Phase 4: Contract (Migration 2)**

Safely drop the old column.

```sql
ALTER TABLE CUSTOMERS DROP COLUMN status;
```

## How NOT to Lock Tables (Safe DDL)

When you execute an `ALTER TABLE`, the database often attempts to acquire an **Access Exclusive Lock**. This lock blocks all `SELECT`, `INSERT`, `UPDATE`, and `DELETE` queries on that table. If the operation takes 10 minutes, your application is down for 10 minutes.

### 1. Adding a Column with a Default Value

**The Danger:** In older versions of PostgreSQL (pre-11) and many other databases, adding a column with a `DEFAULT` forces the database to rewrite every single row on disk to inject the default value, locking the table entirely.

**The Fix:** Add the column as nullable, backfill the data in batches, and then add the constraint.

```sql
-- Step 1: Add the column (Instant, no rewrite)
ALTER TABLE ORDERS ADD COLUMN is_priority BOOLEAN;

-- Step 2: Backfill data in small chunks (See Topic 5)
-- Step 3: Add the default for future rows
ALTER TABLE ORDERS ALTER COLUMN is_priority SET DEFAULT FALSE;

-- Step 4: Make it NOT NULL (See constraints below)
```

### 2. Adding a CHECK or NOT NULL Constraint

**The Danger:** Running `ALTER TABLE... ADD CONSTRAINT` scans the entire table to verify existing rows comply, holding an exclusive lock the entire time.

**The Fix:** Add the constraint as `NOT VALID` first, then validate it concurrently.

```sql
-- Step 1: Enforce constraint for new rows only (Instant lock)
ALTER TABLE PRODUCTS
ADD CONSTRAINT chk_price_positive CHECK (price > 0) NOT VALID;

-- Step 2: Validate existing rows without blocking reads/writes
ALTER TABLE PRODUCTS
VALIDATE CONSTRAINT chk_price_positive;
```

## Adding Indexes Safely

Creating an index scans the table and blocks all write operations (`INSERT`, `UPDATE`, `DELETE`) until the index is fully built. On a multi-gigabyte table, this causes massive outages.

### The Solution: Concurrent Indexing

Most modern databases support building indexes in the background. It takes slightly longer and uses more CPU, but allows normal database traffic to flow completely uninterrupted.

```sql
-- The SAFE way to build an index in production
CREATE INDEX CONCURRENTLY idx_orders_customer_id ON ORDERS (customer_id);
```

**Senior Architect Warning:**

- `CREATE INDEX CONCURRENTLY` **cannot** be executed inside a transaction block (`BEGIN ... COMMIT`). Your migration tool must support running scripts outside of transactions for this to work.
- If a concurrent index build fails (e.g., due to a unique constraint violation or deadlocks), it leaves behind an "INVALID" index. You must explicitly `DROP INDEX CONCURRENTLY` and try again.

## Safe Data Migrations (DML)

If you need to update 50 million rows, a single `UPDATE` statement will bloat the transaction log, use up all available RAM, and likely trigger a lock timeout or deadlock.

### The Solution: Chunking / Batching

Never update all rows at once. Write a script to update rows in small batches, pausing briefly between batches to let the database breathe, replicate to followers, and clear dead tuples (Vacuuming).

**Example: Backfilling a new column using Primary Key boundaries**

Instead of: `UPDATE ORDERS SET is_priority = FALSE WHERE order_status = 'PENDING';`

Do this (usually managed via an external script or a loop block):

```sql
-- Batch 1
UPDATE ORDERS SET is_priority = FALSE
WHERE order_id >= 1 AND order_id < 1000 AND is_priority IS NULL;

-- (Sleep for 50ms to allow replication and clear locks)

-- Batch 2
UPDATE ORDERS SET is_priority = FALSE
WHERE order_id >= 1000 AND order_id < 2000 AND is_priority IS NULL;
```

*Note: Always include **`AND is_priority IS NULL`** so that if the script crashes, it is idempotent and you can safely restart it from the beginning.*

## What You Missed (Advanced Gotchas)

Here are the critical elements of database migrations that often bite scaling teams:

### 1. `lock_timeout` vs. `statement_timeout`

When running migrations, always set a `lock_timeout`.

If your migration tries to `ALTER TABLE`, but a long-running analytical query is currently reading that table, your migration will wait. While the migration waits, it forms a queue, blocking *all subsequent queries* from the application, causing an immediate outage.

```sql
-- Always prefix DDL migrations with a lock timeout
SET lock_timeout TO '5s';
ALTER TABLE CUSTOMERS ADD COLUMN phone_number TEXT;
```

If the migration cannot get the lock in 5 seconds, it fails and crashes the deployment. **This is a good thing.** It is better to fail a deployment than to take down production.

### 2. Migration Concurrency (The Split-Brain Problem)

If your application scales up and deploys 10 new Docker containers simultaneously, all 10 containers might try to run the migration script at the exact same millisecond. This can corrupt your schema or cause deadlocks.

**The Fix:** Ensure your migration framework uses **Advisory Locks** (e.g., `pg_advisory_lock` in Postgres). This guarantees that only one instance of the migration runner can execute at a time.

### 3. Replica Lag

If your read-heavy application uses Read Replicas (Follower databases), running a massive DML batch or a heavy DDL schema change on the Primary database will take time to stream to the replicas. If the lag spikes, your users might read stale data or experience errors. Always monitor replica lag during major data migrations.

### 4. Dropping Tables/Columns (The "Hidden References" Trap)

Before dropping a table or column, ensure it isn't being referenced in:

- Database Views
- Materialized Views
- Stored Procedures / Functions
- Triggers
- Downstream BI tools or Data Warehouses (like Snowflake/BigQuery) that ingest your raw tables via Change Data Capture (CDC).

## Related

- [Rails migrations](../../languages/ruby-on-rails/04-migrations.md)
