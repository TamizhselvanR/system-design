# ActiveRecord Queries & Performance

> ← Back to [Ruby on Rails cheat sheet](../ruby-on-rails.md)

## TL;DR

- **N+1**: `includes` (chooses `preload` = 2 queries or `eager_load` = 1 LEFT JOIN); `joins` to filter by an association without loading it.
- `pluck` returns raw values (fastest); `select` returns objects with only some columns.
- `find_each` / `find_in_batches` for big tables; `exists?` instead of `count` or loading arrays.
- Transactions roll back everything on failure; **pessimistic lock** (`FOR UPDATE`) vs **optimistic lock** (`lock_version` column).

---

## 3. ACTIVERECORD & QUERIES (Performance & Enterprise Patterns)

ActiveRecord is ORM, bridge between Ruby objects and database tables

```rb
# ------------------------------------------
# 1. BASIC QUERIES & SCOPES
# ------------------------------------------
User.find(1)                   # Raises ActiveRecord::RecordNotFound if missing
User.find_by(email: 'a@a.com') # Returns nil if missing
User.where(active: true)       # Returns an ActiveRecord::Relation (chainable)

class Order < ApplicationRecord
  # Scopes are chainable custom queries.
  # Best Practice: Pass arguments using a lambda (->).
  default_scope { where(tenant_id: Current.tenant_id) }

  scope :completed, -> { where(status: 'completed') }
  scope :recent, ->(limit) { order(created_at: :desc).limit(limit) }

  # Usage: Order.completed.recent(10)
end

Order.unscoped.all # Fetches orders across ALL tenants!

# If scope defaults to status: 'pending', rewhere lets you override it cleanly:
Order.rewhere(status: 'completed')

# ------------------------------------------
# 2. SOLVING N+1 QUERIES (Crucial Interview Topic)
# ------------------------------------------
# BAD (N+1 Problem): Fires 1 query for users, plus N queries for posts.
users = User.limit(10)
users.each { |user| puts user.posts.count }

# GOOD (Eager Loading): Fires exactly 2 queries.
# 'includes' decides between 'preload' (2 queries) or 'eager_load' (1 LEFT OUTER JOIN).
users = User.includes(:posts).limit(10)

# FILTERING BY ASSOCIATIONS: Use 'joins' to filter by associated tables
# WITHOUT loading them into memory. Fires 1 query (INNER JOIN).
User.joins(:posts).where(posts: { published: true })

# ------------------------------------------
# 3. MEMORY & PERFORMANCE OPTIMIZATIONS
# ------------------------------------------
# pluck: Returns an array of raw values, skipping ActiveRecord object instantiation (Fastest!).
User.where(active: true).pluck(:id, :email)
# => [[1, "a@a.com"], [2, "b@b.com"]]

# select: Returns ActiveRecord objects, but only fetches specific columns from DB.
User.select(:id, :email).where(active: true)

# ------------------------------------------
# 4. BATCH PROCESSING (For enterprise scale)
# ------------------------------------------
# BAD: Loads all 1,000,000 records into RAM at once, crashing the server.
User.all.each { |u| u.update(status: 'active') }

# GOOD: Loads records in chunks of 1000 (Uses LIMIT and OFFSET/id under the hood).
User.find_each(batch_size: 1000) do |user|
  user.update(status: 'active')
end

# find_in_batches: Yields an ARRAY of records rather than individual objects.
User.find_in_batches(batch_size: 1000) do |users_array|
  # Great for bulk inserting/indexing to a 3rd party service like Elasticsearch
end

# ------------------------------------------
# 5. EXISTENCE CHECKS
# ------------------------------------------
# BAD: Executes a COUNT(*) query or loads array just to check length.
User.where(role: 'admin').count > 0
User.where(role: 'admin').present?

# GOOD: Executes a blazing fast SQL `SELECT 1 FROM users LIMIT 1`.
User.exists?(role: 'admin')

# ------------------------------------------
# 6. TRANSACTIONS & LOCKING
# ------------------------------------------
# Transactions ensure all DB operations succeed, or they ALL roll back.
ActiveRecord::Base.transaction do
  user.deduct_balance(100)
  # IMPORTANT: Always use bang methods (!) inside transactions.
  # Transactions only roll back if an Exception is raised.
  order.update!(status: 'paid')
end

# Pessimistic Locking: Locks the row in the DB (SELECT ... FOR UPDATE)
# Prevents race conditions during concurrent requests (e.g., double charging a wallet).
Account.transaction do
  account = Account.lock.find(1)
  account.balance -= 100
  account.save!
end

# Migration: add_column :users, :lock_version, :integer, default: 0, null: false
# No extra code needed in the model! Rails enables it automatically if the column exists.

# If a race condition happens:
begin
  user.update(name: "New Name")
rescue ActiveRecord::StaleObjectError
  # Handle conflict (e.g., prompt user to reload and try again)
end

# Returns a hash mapping status to total count: {"completed" => 150, "pending" => 12}
Order.group(:status).count
```

## Related

- [SQL: pessimistic vs optimistic locking](../../databases/sql-examples/05-locking-concurrency.md)
- [SQL: indexing & `EXPLAIN`](../../databases/sql-examples/02-indexing-and-query-plans.md)
- [SQL: keyset pagination](../../databases/sql-examples/03-dml-filtering-pagination.md)
