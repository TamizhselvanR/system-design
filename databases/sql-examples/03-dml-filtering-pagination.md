# DML, Filtering & Pagination

> ← Back to [SQL examples](../sql-examples.md)

## TL;DR

- Batch big `UPDATE`/`DELETE`s so one statement doesn't hold huge locks or bloat the log.
- Avoid leading wildcards in `LIKE '%x'` (forces a full scan).
- `OFFSET` pagination gets slower the deeper you go; **keyset (cursor) pagination** filters on the last row's sort key, so page 10,000 costs the same as page 1 with the right index.

**Contents**

- [Data Manipulation Language (DML)](#data-manipulation-language-dml)
- [Core Querying & Filtering](#core-querying--filtering)
- [Cursor-Based Pagination (Keyset Pagination) Example](#cursor-based-pagination-keyset-pagination-example)

---

## Data Manipulation Language (DML)

Using our established **E-Commerce schema** (`CUSTOMERS`, `PRODUCTS`, `ORDERS`), let's perform standard data modifications (`INSERT`, `UPDATE`, `DELETE`) while respecting our database constraints.

### 1. Inserting Data (`INSERT`)

```sql
-- Insert initial customers
INSERT INTO CUSTOMERS (customer_id, email, status) VALUES
(101, 'alice@example.com', 'ACTIVE'),
(102, 'bob@example.com', 'ACTIVE'),
(103, 'charlie@example.com', 'INACTIVE');

-- Insert products (violates chk_price if price <= 0)
INSERT INTO PRODUCTS (product_id, name, price, stock) VALUES
(1, 'Wireless Mouse', 29.99, 150),
(2, 'Mechanical Keyboard', 89.99, 75),
(3, 'USB-C Hub', 19.99, 200);

-- Insert orders referencing customers and products
INSERT INTO ORDERS (order_id, customer_id, product_id, quantity, order_status) VALUES
(1001, 101, 1, 2, 'COMPLETED'),
(1002, 101, 3, 1, 'PENDING'),
(1003, 102, 2, 1, 'PROCESSING');
```

### 2. Modifying Data (`UPDATE`)

```sql
-- Update a customer's status based on business logic
UPDATE CUSTOMERS
SET status = 'SUSPENDED'
WHERE email = 'charlie@example.com';

-- Update product stock after a bulk sale
UPDATE PRODUCTS
SET stock = stock - 2
WHERE product_id = 1;
```

### 3. Removing Data (`DELETE`)

```sql
-- Delete a specific pending order
DELETE FROM ORDERS
WHERE order_id = 1002 AND order_status = 'PENDING';
```

### Senior-Level DML Best Practices

- **Batching Updates/Deletes:** Running `UPDATE` or `DELETE` on millions of rows without a `LIMIT` or batching strategy can lock tables, exhaust transaction logs, and cause massive replication lag. In production, chunk large deletes using primary key ranges.
- **Idempotency:** Ensure automated DML scripts can be rerun safely without throwing unique constraint errors or corrupting existing states.

## Core Querying & Filtering

Using our established **E-Commerce schema** (`CUSTOMERS`, `PRODUCTS`, `ORDERS`), let's explore core querying, filtering, pattern matching, and result pagination.

### 1. Basic Filtering (`WHERE`, `IN`, `AND`/`OR`)

```sql
-- Find active customers
SELECT customer_id, email
FROM CUSTOMERS
WHERE status = 'ACTIVE';

-- Find products within a specific price range
SELECT name, price
FROM PRODUCTS
WHERE price >= 20.00 AND price <= 100.00;
```

### 2. Eliminating Duplicates (`DISTINCT`)

```sql
-- Get a unique list of all order statuses currently in the system
SELECT DISTINCT order_status
FROM ORDERS;
```

### 3. Pattern Matching (`LIKE`)

```sql
-- 1. Starts With: Matches any string beginning with 'alice'
SELECT customer_id, email
FROM CUSTOMERS
WHERE email LIKE 'alice%';

-- 2. Ends With: Matches any string ending with '@example.com'
SELECT customer_id, email
FROM CUSTOMERS
WHERE email LIKE '%@example.com';

-- 3. Contains: Matches any string containing 'admin' anywhere inside it
SELECT customer_id, email
FROM CUSTOMERS
WHERE email LIKE '%admin%';

-- 4. Single Character Wildcard (_): Matches exactly one character
-- E.g., matches 'bob@example.com', 'rob@example.com', etc.
SELECT customer_id, email
FROM CUSTOMERS
WHERE email LIKE '_ob@example.com';

-- 5. Specific Length/Position: Ensures a specific structure
-- Matches an email where the 4th character is an '@' (e.g., 'sam@example.com')
SELECT customer_id, email
FROM CUSTOMERS
WHERE email LIKE '___@%';

-- 6. NOT LIKE: Excludes matches
-- Finds all customers who do NOT use a gmail address
SELECT customer_id, email
FROM CUSTOMERS
WHERE email NOT LIKE '%@gmail.com';

-- 7. ILIKE (PostgreSQL Specific): Case-insensitive pattern matching
-- Matches 'Alice@example.com', 'ALICE@EXAMPLE.COM', 'alice@example.com'
SELECT customer_id, email
FROM CUSTOMERS
WHERE email ILIKE 'alice%';

-- 8. Escaping Wildcards: Searching for actual '%' or '_' characters
-- If you need to find a literal underscore (e.g., 'first_last@example.com')
-- You define an escape character (like '\') and place it before the wildcard
SELECT customer_id, email
FROM CUSTOMERS
WHERE email LIKE '%\_%' ESCAPE '\';
```

### 4. Sorting and Pagination (`ORDER BY`, `LIMIT`, `OFFSET`)

```sql
-- Retrieve the top 5 most expensive products
SELECT name, price
FROM PRODUCTS
ORDER BY price DESC
LIMIT 5;

-- Implement pagination: skip the first 10 rows, fetch the next 10
SELECT order_id, customer_id, created_at
FROM ORDERS
ORDER BY created_at DESC
LIMIT 10 OFFSET 10;
```

### Senior-Level Query Best Practices

- **Avoid Leading Wildcards in `LIKE`:** Using `WHERE email LIKE '%example.com'` forces a full sequential scan because the index cannot optimize a search starting with a wildcard. Use trailing wildcards (`'alice%'`) or full-text search indexes (`GIN` in PostgreSQL) for pattern searches at scale.
- **Pagination Pitfalls:** `OFFSET` becomes extremely slow on large datasets because the database still reads and discards the skipped rows. For high-performance infinite scrolling, use **Keyset Pagination** (cursor-based pagination using the last seen primary key or timestamp).

## Cursor-Based Pagination (Keyset Pagination) Example

Instead of skipping rows via `OFFSET` (which forces the database to scan and discard thousands of rows), **cursor-based pagination** uses the values of the last item from the previous page as a "cursor" to jump straight to the next dataset using an index.

### The Problem with `OFFSET`

```sql
-- SLOW on large tables: Database reads 10,010 rows, discards 10,000, returns 10.
SELECT order_id, created_at FROM ORDERS ORDER BY created_at DESC LIMIT 10 OFFSET 10000;
```

### The Cursor-Based Solution

Assuming the last order on the previous page had:

- `created_at = '2026-06-08 12:00:00'`
- `order_id = 1050`

You pass these values as your cursor parameters into the next query:

```sql
SELECT order_id, customer_id, created_at
FROM ORDERS
WHERE (created_at, order_id) < ('2026-06-08 12:00:00', 1050)
ORDER BY created_at DESC, order_id DESC
LIMIT 10;
```

### Why Senior Engineers Use This

1. **Constant Performance ($O(1)$):** Page 10,000 runs just as fast as Page 1 because the database uses the index (`idx_orders_customer_date`) to jump directly to the row matching the cursor condition.
2. **No Duplicate/Missing Records:** If a new row is inserted while the user is paging, `OFFSET` shifts rows and can cause items to be skipped or duplicated. Keyset pagination remains completely stable.

## Related

- [API cursor pagination](../../fundamentals/api-design.md)
