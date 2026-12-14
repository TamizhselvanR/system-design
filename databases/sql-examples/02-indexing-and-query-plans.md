# Indexing & Query Plans

> ← Back to [SQL examples](../sql-examples.md)

## TL;DR

- `EXPLAIN` shows the plan; `EXPLAIN ANALYSE` actually runs the query. Compare Seq Scan vs Index Scan.
- Index high-selectivity / high-cardinality columns; skip tiny tables and low-cardinality columns.
- **Composite indexes follow the leftmost-prefix rule**; order columns high-to-low cardinality.
- **Partial indexes** (with `WHERE`) suit skewed data; **covering indexes** allow index-only scans.
- Indexes cost writes and storage (bloat, write amplification).
- Logical processing order: FROM → ON → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT.

**Contents**

- [Indexing & Query Execution Plans (`EXPLAIN` / `EXPLAIN ANALYSE`)](#indexing--query-execution-plans-explain--explain-analyse)
- [Database Optimization & Indexing Deep Dive](#database-optimization--indexing-deep-dive)
- [1. Covering Indexes (Index-Only Scans)](#1-covering-indexes-index-only-scans)
- [2. Partial Indexes](#2-partial-indexes)
- [3. Index Bloat & Write Amplification](#3-index-bloat--write-amplification)

---

## Indexing & Query Execution Plans (`EXPLAIN` / `EXPLAIN ANALYSE`)

Using our established **E-Commerce schema** (`CUSTOMERS`, `PRODUCTS`, `ORDERS`), let's optimize data retrieval by creating indexes and inspecting query execution performance.

### Creating Indexes

```sql
-- Create a composite index on ORDERS for customer lookups sorted by date
CREATE INDEX idx_orders_customer_date ON ORDERS (customer_id, created_at DESC);

-- Create an index on PRODUCTS for price filtering
CREATE INDEX idx_products_price ON PRODUCTS (price);
```

### Query Execution Analysis (`EXPLAIN` / `EXPLAIN ANALYSE`)

`EXPLAIN` shows the database query planner's roadmap without executing it, while `EXPLAIN ANALYSE` actually runs the query and compares estimated costs against real-world execution times.

```sql
EXPLAIN ANALYSE
SELECT * FROM ORDERS
WHERE customer_id = 101
ORDER BY created_at DESC;
```

### What `EXPLAIN` Output Looks Like: Without vs. With Index

#### 1. Without Index (Sequential Scan)

If `idx_orders_customer_date` does not exist, the database must scan the entire table:

```sql
Sort  (cost=1542.10..1542.16 rows=25 width=36) (actual time=12.400..12.410 rows=25 loops=1)
  Sort Key: created_at DESC
  Sort Method: quicksort  Memory: 2kB
  ->  Seq Scan on ORDERS  (cost=0.00..1541.25 rows=25 width=36) (actual time=0.045..11.890 rows=25 loops=1)
        Filter: (customerid = 101)
        Rows Removed by Filter: 99975
Planning Time: 0.120 ms
Execution Time: 12.450 ms
```

- **The Problem:** A **Seq Scan** reads every single row from disk into memory. It had to look at 100,000 rows (`Rows Removed by Filter: 99975`) just to find 25 matches, and then explicitly run an expensive `quicksort` operation.

#### 2. With Index (Index Scan)

Using our composite index `idx_orders_customer_date`:

```sql
Index Scan using idx_orders_customer_date on ORDERS  (cost=0.42..8.45 rows=25 width=36) (actual time=0.015..0.025 rows=25 loops=1)
  Index Cond: (customerid = 101)
Planning Time: 0.085 ms
Execution Time: 0.035 ms
```

- **The Improvement:** An **Index Scan** uses a B-Tree structure to jump straight to the exact disk location for `customer_id = 101`. Because the index is *already* sorted by `created_at DESC`, the database skips the sorting step entirely, dropping execution time from milliseconds to microseconds.

## Database Optimization & Indexing Deep Dive

### 1. When to Use vs. When NOT to Use an Index

#### When to Use an Index

- **High Selectivity & Cardinality:** Columns with many unique values (e.g., `email`, `user_id`, `transaction_id`) where a query filters down to a tiny fraction of total rows.
- **Foreign Keys:** Always index foreign key columns (`customer_id`, `product_id`) to prevent full table scans during `JOIN` operations.
- **Sorting & Grouping:** Columns frequently used in `ORDER BY`, `GROUP BY`, or distinct checks can bypass costly explicit sort operations if an index is already sorted in that order.

#### When NOT to Use an Index

- **Small Tables:** If a table has only a few hundred rows, a **Sequential Scan** (reading the entire table sequentially from disk) is often faster than reading an index tree and then jumping to disk.
- **Low Cardinality Columns:** Columns with very few distinct values (e.g., a boolean `is_active` flag split 50/50, or a `gender` column with two options). The database optimizer will often ignore the index and choose a sequential scan anyway.
- **Write-Heavy Tables:** Every time you `INSERT`, `UPDATE`, or `DELETE` a row, **every single index** on that table must also be updated. Too many indexes will tank your write performance.

### 2. Logical Query Processing Order (How SQL is Executed)

Many developers write queries starting with `SELECT`, but the database engine processes them in a completely different logical order. Knowing this sequence is vital for optimization and debugging:

1. **`FROM`** (and any `JOIN` operations) — *Determines the base data set.*
2. **`ON`** — *Applies join conditions.*
3. **`OUTER`** — *Retains unmatched rows if it's a left/right join.*
4. **`WHERE`** — *Filters raw rows based on conditions.*
5. **`GROUP BY`** — *Groups the remaining rows.*
6. **`HAVING`** — *Filters aggregated groups.*
7. **`SELECT`** — *Evaluates expressions and selects final columns.*
8. **`DISTINCT`** — *Removes duplicate rows.*
9. **`ORDER BY`** — *Sorts the final result set.*
10. **`LIMIT / OFFSET`** — *Paginates the output.*

> *Why this matters:* This is why you cannot use a column alias defined in your `SELECT` clause inside your `WHERE` clause—`WHERE` executes *before* `SELECT` has even named those columns!

### 3. Composite Indexes & The Leftmost Prefix Rule

A **composite index** indexes multiple columns in a specific order (e.g., `(customer_id, order_status, created_at)`).

#### The Leftmost Prefix Rule

The database can *only* use a composite index if the query filters by the **leftmost columns** of that index in order. It cannot skip columns from the left.

#### Examples with Index `(customer_id, order_status, created_at)`

- **Will Use Index (Full Match):**SQL
  ```sql
  SELECT * FROM ORDERS WHERE customer_id = 101 AND order_status = 'COMPLETED';
  ```
- **Will Use Index (Leftmost Prefix):**SQL
  ```sql
  SELECT * FROM ORDERS WHERE customer_id = 101;
  ```

  <p>
  *(Even though **`order_status`** and **`created_at`** are omitted, it uses the leftmost column **`customer_id`**).*
  </p>
- **Will NOT Use Index (Skipped Leftmost):**SQL
  ```sql
  SELECT * FROM ORDERS WHERE order_status = 'COMPLETED';
  ```

  <p>
  *(Because **`customer_id`** was skipped, the database cannot use the index and falls back to a sequential scan).*
  </p>

When dealing with low cardinality columns (like a boolean flag or a status with few values, especially a near 50/50 split), a standard standalone index fails because fetching half the table via an index causes random disk I/O, which is slower than a sequential scan.

To achieve faster querying on low cardinality columns, senior engineers use three primary architectural strategies:

### Strategy 1: Composite Indexing (High-to-Low Cardinality)

If you frequently query a low-cardinality column alongside a high-cardinality column, combine them into a **composite index**. **Crucial Rule:** The high-cardinality column *must* come first in the index definition.

#### How it works

The database first filters down rapidly using the high-cardinality column (e.g., `customer_id`), and then checks the low-cardinality column (`order_status`) within that narrow subset.

```sql
-- Create composite index: High cardinality first, low cardinality second
CREATE INDEX idx_orders_cust_status ON ORDERS (customer_id, order_status);

-- Query benefits from the index because customer_id narrows the rows instantly
SELECT * FROM ORDERS
WHERE customer_id = 101 AND order_status = 'PENDING';
```

### Strategy 2: Partial Indexes (Filtered Indexes)

If the low-cardinality column is **skewed** (e.g., 98% of rows are `ACTIVE` and only 2% are `SUSPENDED`), a standard index is useless for finding `ACTIVE` rows, but a **partial index** indexing *only* the rare rows is blazing fast and tiny in size.

#### How it works

You add a `WHERE` clause directly to the index creation command. The database ignores the 98% bulk and only indexes the 2%.

```sql
-- Create an index ONLY for suspended customers
CREATE INDEX idx_customers_suspended
ON CUSTOMERS (email)
WHERE status = 'SUSPENDED';

-- Query instantly uses the partial index
SELECT email FROM CUSTOMERS WHERE status = 'SUSPENDED';
```

### Strategy 3: Table Partitioning (Partition Pruning)

If the table has millions of rows and a low-cardinality column divides the data logically (e.g., `region` or `order_status`), use **declarative table partitioning**.

#### How it works

The database splits the table into physically separate sub-tables under the hood. When you query a specific low-cardinality value, the query planner executes **partition pruning**—completely ignoring and skipping the physical files of the other partitions.

```sql
-- Create a parent table partitioned by order_status
CREATE TABLE ORDERS (
  order_id INTEGER,
  customer_id INTEGER,
  order_status TEXT,
  created_at TIMESTAMP
) PARTITION BY LIST (order_status);

-- Create physical partitions
CREATE TABLE ORDERS_COMPLETED PARTITION OF ORDERS
FOR VALUES IN ('COMPLETED');

CREATE TABLE ORDERS_PENDING PARTITION OF ORDERS
FOR VALUES IN ('PENDING');

-- Querying for pending orders scans ONLY the PENDING partition table
SELECT * FROM ORDERS WHERE order_status = 'PENDING';
```

## 1. Covering Indexes (Index-Only Scans)

### What it is

Normally, an index helps the database *find* the row, but the database still has to make a second trip to the main table storage (the heap) to retrieve the actual column values. A **covering index** includes *all* the columns needed for a specific query either in its definition or via an `INCLUDE` clause. This allows an **Index-Only Scan**, meaning the database satisfies the entire request straight from the index memory cache without ever touching the table blocks on disk.

Suppose you frequently run a query to get a customer's email and status based on their ID.

```sql
-- 1. Create a table
CREATE TABLE CUSTOMERS (
  customer_id INT PRIMARY KEY,
  email TEXT,
  status TEXT,
  phone TEXT,
  address TEXT
);

-- 2. Create a covering index using an INCLUDE clause (PostgreSQL style)
-- The index key is customer_id, but it "carries" email and status along with it.
CREATE INDEX idx_customers_covering
ON CUSTOMERS (customer_id)
INCLUDE (email, status);

-- 3. The Query
EXPLAIN ANALYSE
SELECT email, status
FROM CUSTOMERS
WHERE customer_id = 101;
```

### How the `EXPLAIN` Output Looks

```sql
Index Only Scan using idx_customers_covering on CUSTOMERS  (cost=0.15..8.17 rows=1 width=32)
  Index Cond: (customerid = 101)
  Heap Fetches: 0
Planning Time: 0.080 ms
Execution Time: 0.015 ms
```

- **The Win:** Notice `Heap Fetches: 0`. The database didn't read the main table at all; it grabbed `email` and `status` straight out of the index tree, resulting in blazing-fast execution.

## 2. Partial Indexes

### What it is

Instead of indexing every single row in a large table, a **partial index** builds an index on a subset of rows defined by a `WHERE` clause. This is ideal when data is heavily skewed (e.g., 99% of orders are `COMPLETED` and only 1% are `PENDING`).

### Example

If you only ever query `PENDING` orders to process them, indexing all 10 million rows wastes massive amounts of RAM and disk space.

```sql
-- Create a partial index containing ONLY pending orders
CREATE INDEX idx_orders_pending_only
ON ORDERS (created_at)
WHERE order_status = 'PENDING';

-- This query WILL use the partial index because it matches the index's WHERE clause
EXPLAIN SELECT * FROM ORDERS
WHERE order_status = 'PENDING'
ORDER BY created_at DESC;

-- This query WILL NOT use the partial index because it asks for 'COMPLETED' orders
EXPLAIN SELECT * FROM ORDERS
WHERE order_status = 'COMPLETED'
ORDER BY created_at DESC;
```

### Why Senior Engineers Use It

- **Disk & RAM Efficiency:** The index might only be 20MB instead of 2GB, meaning it fits entirely inside the database’s RAM cache.
- **Faster Writes:** When inserting a `COMPLETED` order, the database completely ignores updating this index, reducing write overhead.

## 3. Index Bloat & Write Amplification

### What is Index Bloat?

When you perform heavy `UPDATE`, `INSERT`, and `DELETE` operations over time, the database B-Tree index structure splits pages to make room. When rows are deleted or updated, those index pages are left mostly empty, creating a fragmented, oversized index tree known as **bloat**.

- *The Impact:* A bloated index takes up unnecessary disk space and forces the database to read multiple empty disk pages just to find a single record, degrading cache efficiency.

### What is Write Amplification?

Write amplification occurs when a single logical write operation (like updating a user's email address) triggers multiple physical write operations across the system.

- *The Impact:* If a table has a primary key and **5 secondary indexes**, a single `UPDATE` to the user's row forces the database to modify the data row *plus* rewrite pointers in all 6 indexes. This multiplies disk I/O and slows down write-heavy applications.

### Production Maintenance Example

Databases like PostgreSQL do not automatically compact bloated B-Trees during normal operations. To fix index bloat in production without locking the table for writes, engineers use **concurrent rebuilding**:

```sql
-- Rebuilds the index in the background without blocking reads or writes (PostgreSQL)
REINDEX INDEX CONCURRENTLY idx_orders_customer_date;
```

## Related

- [Rails: adding indexes safely](../../languages/ruby-on-rails/04-migrations.md)
- [SQL internals](../sql.md)
