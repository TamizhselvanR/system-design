# Aggregations, Joins & CTEs

> ← Back to [SQL examples](../sql-examples.md)

## TL;DR

- `WHERE` filters rows before grouping (and can use indexes); `HAVING` filters groups after aggregation.
- Joins: `INNER` (matches only), `LEFT` (all left rows), `RIGHT`, `FULL OUTER`. Always index foreign-key columns.
- `CASE` adds if/else logic inside queries; **CTEs** (`WITH`) make queries readable and can be recursive for hierarchies.

**Contents**

- [Aggregations & Grouping](#aggregations--grouping)
- [Table Joins](#table-joins)
- [Advanced Flow Control & Subqueries (CTEs)](#advanced-flow-control--subqueries-ctes)

---

## Aggregations & Grouping

Using our established **E-Commerce schema** (`CUSTOMERS`, `PRODUCTS`, `ORDERS`), let's summarize data using aggregate functions, group rows, and filter aggregated results.

### 1. Basic Aggregate Functions (`COUNT`, `SUM`, `AVG`, `MAX`)

```sql
-- Count total number of products and find the average price
SELECT
    COUNT(*) AS total_products,
    AVG(price) AS average_price,
    MAX(price) AS max_price
FROM PRODUCTS;

-- Calculate total quantity ordered for a specific product
SELECT
    product_id,
    SUM(quantity) AS total_quantity_sold
FROM ORDERS
WHERE product_id = 1
GROUP BY product_id;
```

### 2. Grouping and Filtering Groups (`GROUP BY` & `HAVING`)

```sql
-- Find total items ordered per customer, keeping only those who ordered more than 1 item in total
SELECT
    customer_id,
    SUM(quantity) AS total_items_ordered
FROM ORDERS
GROUP BY customer_id
HAVING SUM(quantity) > 1;
```

### Senior-Level Architecture Notes: `WHERE` vs. `HAVING`

- **`WHERE` clause** filters **raw rows** *before* any grouping or aggregation takes place. It can leverage indexes.
- **`HAVING` clause** filters **aggregated groups** *after* the `GROUP BY` and aggregate functions have executed. It cannot use standard indexes directly and is generally more expensive.
- *Optimization Rule:* Always filter out rows using `WHERE` *first* to reduce the dataset size before running an expensive `GROUP BY` and `HAVING` pass.

## Table Joins

Using our established **E-Commerce schema** (`CUSTOMERS`, `PRODUCTS`, `ORDERS`), let's combine related data across multiple tables using different types of joins.

### 1. Inner Join (`INNER JOIN`)

Returns *only* the rows that have matching values in both tables.

```sql
-- Retrieve order IDs, customer emails, and quantities for all valid orders
SELECT
    o.order_id,
    c.email,
    o.quantity,
    o.order_status
FROM ORDERS o
INNER JOIN CUSTOMERS c ON o.customer_id = c.customer_id;
```

### 2. Left Outer Join (`LEFT JOIN`)

Returns *all* rows from the left table, and the matched rows from the right table. If there is no match, the right-side columns return `NULL`.

```sql
-- List ALL customers, including those who have never placed an order
SELECT
    c.customer_id,
    c.email,
    o.order_id,
    o.order_status
FROM CUSTOMERS c
LEFT JOIN ORDERS o ON c.customer_id = o.customer_id;
```

### 3. Right Outer Join (`RIGHT JOIN`)

Returns *all* rows from the right table, and the matched rows from the left table. *(Note: In databases like PostgreSQL, this mirrors a swapped Left Join).*

```sql
-- List all orders, ensuring every product reference is captured
SELECT
    p.name AS product_name,
    o.order_id,
    o.quantity
FROM ORDERS o
RIGHT JOIN PRODUCTS p ON o.product_id = p.product_id;
```

### 4. Full Outer Join (`FULL OUTER JOIN`)

Returns all records when there is a match in either the left or the right table records. Rows with no match on either side will show `NULL` for the missing side.

```sql
-- View all customers and all products side-by-side or un-matched
SELECT
    c.email,
    p.name AS product_name
FROM CUSTOMERS c
FULL OUTER JOIN ORDERS o ON c.customer_id = o.customer_id
FULL OUTER JOIN PRODUCTS p ON o.product_id = p.product_id;
```

### Senior-Level Join Best Practices

- **Index Foreign Keys:** Always ensure foreign key columns (`customer_id`, `product_id`) have indexes. Without an index, performing an `INNER JOIN` forces the database to run a nested loop or expensive hash join across unindexed tables, crashing performance on large datasets.
- **Avoid `SELECT *` in Production Joins:** Explicitly select the columns you need. `SELECT *` can lead to ambiguous column name collisions (e.g., if both tables have an `id` or `created_at` column) and pulls unnecessary data volume across the network.

## Advanced Flow Control & Subqueries (CTEs)

Using our established **E-Commerce schema** (`CUSTOMERS`, `PRODUCTS`, `ORDERS`), let's implement conditional logic using `CASE` statements and modularize complex queries using Common Table Expressions (CTEs).

### 1. Conditional Logic (`CASE` Statement)

The `CASE` statement acts like an `if-else` block directly inside your SQL queries to transform or categorize data on the fly.

```sql
-- Categorize products into pricing tiers
SELECT
    name,
    price,
    CASE
        WHEN price > 50.00 THEN 'Premium'
        WHEN price BETWEEN 20.00 AND 50.00 THEN 'Standard'
        ELSE 'Budget'
    END AS price_tier
FROM PRODUCTS;
```

### 2. Common Table Expressions (CTEs / `WITH` Clause)

CTEs provide a readable, temporary result set that you can reference within a `SELECT`, `INSERT`, `UPDATE`, or `DELETE` statement. They drastically clean up deeply nested subqueries.

```sql
-- Find customers whose total order volume is above average
WITH customer_totals AS (
    SELECT
        customer_id,
        SUM(quantity) AS total_quantity
    FROM ORDERS
    GROUP BY customer_id
)
SELECT
    c.email,
    ct.total_quantity
FROM CUSTOMERS c
INNER JOIN customer_totals ct ON c.customer_id = ct.customer_id
WHERE ct.total_quantity > (SELECT AVG(total_quantity) FROM customer_totals);
```

### 3. Recursive CTEs (Folder Tree)

A **recursive CTE** references itself, so it can walk a tree of any depth in a single query. It has two parts joined by `UNION ALL`:

1. **Anchor member:** the starting row(s), run once.
2. **Recursive member:** joins the CTE back to the table to find the next level. It repeats until it returns no new rows.

Example schema: folders nest inside other folders, and files live in a folder. A root folder has `parent_folder_id = NULL`.

```sql
CREATE TABLE FOLDERS (
  folder_id INTEGER PRIMARY KEY,
  parent_folder_id INTEGER NULL,
  folder_name TEXT NOT NULL,
  CONSTRAINT fk_parent_folder FOREIGN KEY (parent_folder_id) REFERENCES FOLDERS (folder_id)
);

CREATE TABLE FILES (
  file_id INTEGER PRIMARY KEY,
  folder_id INTEGER NOT NULL,
  file_name TEXT NOT NULL,
  CONSTRAINT fk_file_folder FOREIGN KEY (folder_id) REFERENCES FOLDERS (folder_id)
);

-- Always index the column the recursion joins on
CREATE INDEX idx_folders_parent ON FOLDERS (parent_folder_id);
CREATE INDEX idx_files_folder ON FILES (folder_id);

INSERT INTO FOLDERS (folder_id, parent_folder_id, folder_name) VALUES
  (1, NULL, 'root'),
  (2, 1, 'documents'),
  (3, 1, 'photos'),
  (4, 2, 'invoices'),
  (5, 2, 'contracts'),
  (6, 4, '2026');

INSERT INTO FILES (file_id, folder_id, file_name) VALUES
  (1, 1, 'readme.txt'),
  (2, 2, 'notes.md'),
  (3, 3, 'beach.jpg'),
  (4, 4, 'inv-001.pdf'),
  (5, 6, 'inv-2026-01.pdf'),
  (6, 6, 'inv-2026-02.pdf');
```

Resulting tree:

```
root (1)
├── documents (2)
│   ├── invoices (4)
│   │   └── 2026 (6)
│   └── contracts (5)
└── photos (3)
```

#### a) Find all subfolders of a folder (top-down)

```sql
-- Every folder under 'documents' (folder_id = 2), with its depth
WITH RECURSIVE folder_tree AS (
    -- Anchor: the starting folder
    SELECT folder_id, parent_folder_id, folder_name, 0 AS depth
    FROM FOLDERS
    WHERE folder_id = 2

    UNION ALL

    -- Recursive: children of whatever the previous step found
    SELECT f.folder_id, f.parent_folder_id, f.folder_name, ft.depth + 1
    FROM FOLDERS f
    INNER JOIN folder_tree ft ON f.parent_folder_id = ft.folder_id
)
SELECT folder_id, folder_name, depth
FROM folder_tree
ORDER BY depth, folder_id;
```

| folder_id | folder_name | depth |
| :--- | :--- | :--- |
| 2 | documents | 0 |
| 4 | invoices | 1 |
| 5 | contracts | 1 |
| 6 | 2026 | 2 |

#### b) Find all files inside a folder and every subfolder

```sql
WITH RECURSIVE folder_tree AS (
    SELECT folder_id FROM FOLDERS WHERE folder_id = 2
    UNION ALL
    SELECT f.folder_id
    FROM FOLDERS f
    INNER JOIN folder_tree ft ON f.parent_folder_id = ft.folder_id
)
SELECT fl.file_id, fl.file_name, fl.folder_id
FROM FILES fl
INNER JOIN folder_tree ft ON fl.folder_id = ft.folder_id
ORDER BY fl.file_id;
```

Returns `notes.md`, `inv-001.pdf`, `inv-2026-01.pdf`, `inv-2026-02.pdf`. Swap the select for `COUNT(*)` to get the total file count under a folder.

#### c) Find the path to the root (bottom-up, breadcrumbs)

```sql
-- Walk UP from folder 6 to the root
WITH RECURSIVE ancestors AS (
    SELECT folder_id, parent_folder_id, folder_name, 0 AS levels_up
    FROM FOLDERS
    WHERE folder_id = 6

    UNION ALL

    SELECT f.folder_id, f.parent_folder_id, f.folder_name, a.levels_up + 1
    FROM FOLDERS f
    INNER JOIN ancestors a ON f.folder_id = a.parent_folder_id
)
SELECT folder_name, levels_up
FROM ancestors
ORDER BY levels_up DESC;   -- root first: root > documents > invoices > 2026
```

#### Gotchas

- **Syntax:** `WITH RECURSIVE` works in PostgreSQL and MySQL 8.0+. SQL Server and Oracle omit the `RECURSIVE` keyword.
- **Infinite loops:** if the data has a cycle (folder A is inside B and B is inside A), the query never terminates. Guard with a depth limit (`WHERE ft.depth < 20`), or in PostgreSQL track visited IDs in an array. MySQL stops at `cte_max_recursion_depth` (default 1000) and PostgreSQL has no default limit.
- **`UNION ALL` vs `UNION`:** `UNION ALL` is the norm. `UNION` de-duplicates every iteration, which is slower, though it also stops simple cycles.
- **Performance:** index `parent_folder_id`, or each recursion step does a full table scan.
- **Alternatives for very deep or hot trees:** store a materialized path (`/1/2/4/`), a closure table, or nested sets, so reads need no recursion.

### Senior-Level Architecture Notes

- **Recursive CTEs:** CTEs can also be recursive (using `UNION ALL`), making them extremely powerful for traversing hierarchical data structures like organizational charts, category trees, or multi-level referral networks. See the folder-tree example in section 3 above.
- **Performance Warning:** Standard CTEs act as optimization fences in some database engines (though modern PostgreSQL optimizes them automatically). If a CTE is used multiple times or filters a massive dataset without indexes, materialize it or use a temporary table for heavy batch jobs.
