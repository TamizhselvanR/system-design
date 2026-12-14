# Locking & Concurrency

> ← Back to [SQL examples](../sql-examples.md)

## TL;DR

- **Pessimistic** (`SELECT ... FOR UPDATE`): lock on read; safest, best for high contention (money, stock), but blocks.
- **Optimistic**: version column; update only `WHERE version = ?`; no locks, best when conflicts are rare, retry on conflict.
- **Deadlock** = two transactions waiting on each other's locks (typically opposite lock order).
- Reduce deadlocks: consistent lock order, short transactions, retry on failure.

**Contents**

- [Concurrency Control & Locking](#concurrency-control--locking)
  - [1. Pessimistic Locking (`SELECT ... FOR UPDATE`)](#1-pessimistic-locking-select--for-update)
  - [2. Optimistic Locking](#2-optimistic-locking)
  - [Summary Checklist: Pessimistic vs. Optimistic](#summary-checklist-pessimistic-vs-optimistic)
  - [What is a SQL Deadlock?](#what-is-a-sql-deadlock)
  - [The Classic Example](#the-classic-example)
  - [How to Prevent Deadlocks](#how-to-prevent-deadlocks)

---

## Concurrency Control & Locking

When multiple users or microservices read and write to the database simultaneously, **race conditions** can occur. Without proper concurrency control, you risk double-booking inventory, withdrawing money that doesn't exist, or overwriting someone else's updates.

Databases handle this using two primary locking strategies: **Pessimistic Locking** and **Optimistic Locking**.

### 1. Pessimistic Locking (`SELECT ... FOR UPDATE`)

"Assume conflicts will happen, so lock the data row immediately upon reading it."

When you use pessimistic locking, other transactions attempting to read or modify that exact row are blocked (forced to wait) until your transaction commits or rolls back.

#### When to Use

High-stakes transactions where data integrity is critical and concurrent updates to the *same record* happen frequently (e.g., ticket booking systems, last-item e-commerce checkouts).

```sql
-- Step 1: Start a transaction
BEGIN TRANSACTION;

-- Step 2: Read the product stock and LOCK the row exclusively
SELECT stock
FROM PRODUCTS
WHERE product_id = 1
FOR UPDATE;

SELECT stock
FROM PRODUCTS
WHERE product_id = 1
FOR UPDATE SKIP LOCKED; // fetch only rows which are not locked

-- (At this point, any other query trying to SELECT ... FOR UPDATE on product_id = 1
-- will hang and wait for this transaction to finish).

-- Step 3: Application logic checks if stock >= requested quantity (e.g., 2)
-- If valid, update the stock:
UPDATE PRODUCTS
SET stock = stock - 2
WHERE product_id = 1;

-- Step 4: Commit the transaction, releasing the lock
COMMIT;
```

#### The Trade-off

- **Pros:** 100% safe from race conditions; absolute consistency.
- **Cons:** Reduces concurrency. If transaction A takes a long time, transactions B, C, and D block, leading to connection pool exhaustion and potential **deadlocks**.

### 2. Optimistic Locking

"Assume conflicts are rare, so let everyone read and edit data freely without locking anything. Instead, check if the data changed right before saving."

Optimistic locking typically relies on a **version column** (`version INT`) or a timestamp.

#### When to Use

Low-conflict environments where reads heavily outnumber writes, or where users edit records over a long duration (e.g., updating a user profile form, collaborative document editing).

```sql
-- Step 1: Read the user record and note the current version (e.g., version = 3)
SELECT name, email, version
FROM CUSTOMERS
WHERE customer_id = 101;

-- Step 2: User modifies data in the UI.
-- When saving, increment the version and check if it still matches version 3 in the WHERE clause:
UPDATE CUSTOMERS
SET email = 'new_alice@example.com',
    version = version + 1
WHERE customer_id = 101 AND version = 3;
```

#### How Conflict Detection Works

- If another request updated Alice's email a millisecond ago, the database row's version is now `4`.
- Your `UPDATE` statement will match **0 rows** because `version = 3` no longer exists.
- Your application catches this (e.g., `Rows Affected == 0`), rolls back, and informs the user: *"Someone else modified this record. Please refresh and try again."*

#### The Trade-off

- **Pros:** Blazing fast, zero database locks, highly scalable.
- **Cons:** Requires application-level logic to handle retries or user prompts when a conflict occurs.

### Summary Checklist: Pessimistic vs. Optimistic

| **Feature** | **Pessimistic Locking (FOR UPDATE)** | **Optimistic Locking (Version Column)** |
| --- | --- | --- |
| **Strategy** | Lock early, lock hard | Lock nothing, verify at write time |
| **Best For** | High contention, short-lived critical sections | Low contention, long-lived UI interactions |
| **Performance Risk** | Thread blocking, deadlocks | Failed writes requiring retry logic |

### What is a SQL Deadlock?

A deadlock occurs when two active transactions are each waiting for the other to release a lock on a piece of data. Because neither transaction can proceed until the other finishes, they are stuck in an infinite loop.

When this happens, the SQL database engine (like PostgreSQL, MySQL, or SQL Server) intervenes, detects the deadlock, and forcefully kills one of the transactions (called the "deadlock victim") so the other can complete.

### The Classic Example

The most common way a deadlock happens is when two transactions update the same two rows or tables, but in **opposite orders**.

Imagine a banking app where two transfers happen at the exact same millisecond:

- **Transaction 1:** Transfers ₹100 from Account A to Account B.
- **Transaction 2:** Transfers ₹50 from Account B to Account A.

Here is how the SQL execution timeline leads to a deadlock:

#### Setup

```py
CREATE TABLE accounts (id INT PRIMARY KEY, balance DECIMAL);
INSERT INTO accounts (id, balance) VALUES (1, 1000), (2, 1000);
```

#### The Execution Timeline

| **Time** | **Transaction 1 (T1)** | **Transaction 2 (T2)** | **State** |
| --- | --- | --- | --- |
| **1** | `BEGIN TRANSACTION;` | `BEGIN TRANSACTION;` | Both start. |
| **2** | `UPDATE accounts SET balance = balance - 100 WHERE id = 1;` |  | T1 successfully acquires an exclusive lock on **Row 1**. |
| **3** |  | `UPDATE accounts SET balance = balance - 50 WHERE id = 2;` | T2 successfully acquires an exclusive lock on **Row 2**. |
| **4** | `UPDATE accounts SET balance = balance + 100 WHERE id = 2;` |  | T1 needs Row 2, but T2 has it locked. **T1 goes into a WAITING state.** |
| **5** |  | `UPDATE accounts SET balance = balance + 50 WHERE id = 1;` | T2 needs Row 1, but T1 has it locked. **T2 goes into a WAITING state.** |
| **6** | **DEADLOCK!** | **DEADLOCK!** | The database kills one transaction and rolls it back. |

### How to Prevent Deadlocks

You cannot prevent deadlocks entirely in high-traffic applications, but you can drastically reduce them by following one golden rule:

**Always access tables and rows in the exact same order.**

If both Transaction 1 and Transaction 2 were programmed to *always* update the lower Account ID first and the higher Account ID second, the deadlock would never happen.

If they followed that rule:

1. T1 locks Row 1.
2. T2 tries to lock Row 1, but gets put into a waiting state immediately.
3. T1 locks Row 2, finishes its work, and commits.
4. The locks are released, and T2 successfully proceeds.

## Related

- [Row locking cheat sheet](../sql.md)
- [Rails locking](../../languages/ruby-on-rails/02-activerecord-queries.md)
- [Idempotency](../../fundamentals/idempotency-distributed-transactions.md)
