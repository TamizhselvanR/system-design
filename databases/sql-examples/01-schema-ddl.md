# Schema Design & Constraints

> ← Back to [SQL examples](../sql-examples.md)

## TL;DR

- Uses one running example: an **e-commerce** schema (customers, products, orders).
- Push integrity into the database with `CHECK` (non-negative stock, positive prices), `NOT NULL`, `UNIQUE` and foreign keys.
- The file includes the full DDL plus senior-level notes on domain integrity.

---

## Schema Design & Constraints (DDL)

To build a clean, consistent data model for our cheat sheet, let's establish an **E-Commerce domain** (`CUSTOMERS`, `PRODUCTS`, and `ORDERS`). This exact schema will be used across all subsequent DML, querying, joining, and advanced topics.

### E-Commerce Schema Definition

```sql
-- Create Customers table
CREATE TABLE CUSTOMERS (
  customer_id INTEGER PRIMARY KEY,
  email TEXT NOT NULL UNIQUE,
  status TEXT NOT NULL DEFAULT 'ACTIVE',
  CONSTRAINT chk_status CHECK (status IN ('ACTIVE', 'INACTIVE', 'SUSPENDED'))
);

-- Create Products table
CREATE TABLE PRODUCTS (
  product_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  price NUMERIC(10, 2) NOT NULL,
  stock INT NOT NULL,
  CONSTRAINT chk_price CHECK (price > 0),
  CONSTRAINT chk_stock CHECK (stock >= 0)
);

-- Create Orders table with Foreign Keys
CREATE TABLE ORDERS (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL,
  product_id INTEGER NOT NULL,
  quantity INT NOT NULL,
  order_status TEXT DEFAULT 'PENDING',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,

  CONSTRAINT fk_customer FOREIGN KEY (customer_id) REFERENCES CUSTOMERS (customer_id),
  CONSTRAINT fk_product FOREIGN KEY (product_id) REFERENCES PRODUCTS (product_id),
  CONSTRAINT chk_qty CHECK (quantity > 0)
);
```

### Senior-Level Architecture Notes

- **Enforcing Domain Integrity:** Using `CHECK` constraints (like ensuring stock is non-negative and prices are positive) prevents invalid business states at the database level rather than relying solely on application code.
- **Referential Integrity:** Foreign keys (`fk_customer`, `fk_product`) ensure orphan records cannot exist in the `ORDERS` table.

## Related

- [Database selection matrix](../master.md)
- [SQL internals: ACID & MVCC](../sql.md)
