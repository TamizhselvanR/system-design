# Migrations & Zero-Downtime

> ← Back to [Ruby on Rails cheat sheet](../ruby-on-rails.md)

## TL;DR

- Big-table migrations must never lock: use **expand and contract** for renames and drops.
- Dropping a column takes **3 releases**: (M) add `ignore_column` and remove code references, (M+1) drop it in a post-deploy migration, (M+2) remove the `ignore_column` rule.
- Add indexes `CONCURRENTLY` (outside a transaction); add foreign keys with `validate: false`, then validate later.
- Don't backfill data inside a schema migration; enqueue a background job.
- Prefer **partial indexes**; check `EXPLAIN ANALYZE` before adding one. De-duplication runs in 3 milestones: prevent, clean up and index, finalize.

**Contents**

- [6. DATABASE MIGRATIONS (Zero-Downtime & Enterprise Patterns)](#6-database-migrations-zero-downtime--enterprise-patterns)
- [1. The "Expand and Contract" Pattern (Zero-Downtime Renames/Drops)](#1-the-expand-and-contract-pattern-zero-downtime-renamesdrops)
- [2. Safe Foreign Key Constraints (`validate: false`)](#2-safe-foreign-key-constraints-validate-false)
- [3. Adding Columns with Non-Constant Defaults Safely](#3-adding-columns-with-non-constant-defaults-safely)
- [🚫 The Hard Limits & "Do Not"s](#-the-hard-limits--do-nots)
- [🛑 When to AVOID Adding an Index](#-when-to-avoid-adding-an-index)
- [🛠️ Migration & Deployment Workflow](#-migration--deployment-workflow)
- [🎯 Partial Indexes (Highly Recommended)](#-partial-indexes-highly-recommended)
- [Avoiding Downtime in Migrations](#avoiding-downtime-in-migrations)
- [1. Dropping Columns (The 3-Release Rule)](#1-dropping-columns-the-3-release-rule)
- [2. Renaming Columns (Small vs. Large Tables)](#2-renaming-columns-small-vs-large-tables)
- [3. Golden Rules for Zero-Downtime Migrations](#3-golden-rules-for-zero-downtime-migrations)
- [De-Duplications](#de-duplications)
- [Milestone 1: Stop the Bleeding (Prevention)](#milestone-1-stop-the-bleeding-prevention)
- [Milestone 2: Cleanup and Indexing](#milestone-2-cleanup-and-indexing)
- [Milestone 3: Finalization](#milestone-3-finalization)

---

## 6. DATABASE MIGRATIONS (Zero-Downtime & Enterprise Patterns)

In an enterprise environment, your database has millions of rows. A poorly written migration will lock tables, cause timeouts, and take the application offline.

```rb
rails generate migration RenameDateInEvents # creates only with change

# Rename column syntax
class RenameDateInEvents < ActiveRecord::Migration[7.0]
  def change
    rename_column(:events, :date, :end_time)
  end
end
```

```rb
rails generate migration AddStartTimeToEvents start_time:timestamp

class AddStartTimeToEvents < ActiveRecord::Migration[7.0]
  def change
    add_column :events, :start_time, :timestamp
  end
end

```

```rb
# ==========================================
# 6. DATABASE MIGRATIONS
# ==========================================

# ------------------------------------------
# 1. ADDING COLUMNS & DEFAULT VALUES SAFELY
# ------------------------------------------
class AddStatusToUsers < ActiveRecord::Migration[7.1]
  def change
    # BAD: In older Postgres versions, adding a default value rewrites the
    # entire table, locking it for minutes/hours.
    # add_column :users, :status, :string, default: 'active'

    # GOOD: In modern Postgres (11+) / Rails, this is usually safe.
    # However, for huge tables, it's safer to add the column, then update data in batches,
    # or use database-level constraints.
    add_column :users, :status, :string, default: "active", null: false
  end
end

# ------------------------------------------
# 2. ADDING INDEXES WITHOUT LOCKING (PostgreSQL)
# ------------------------------------------
# If you add an index normally on a 50GB table, the table is locked for writes
# until the index finishes building (DOWNTIME!).
class AddIndexToUserEmails < ActiveRecord::Migration[7.1]
  # IMPORTANT: Must disable DDL transactions to use concurrent algorithms
  disable_ddl_transaction!

  def change
    # GOOD: algorithm: :concurrently builds the index in the background
    # without locking the table for writes.
    add_index :users, :email, unique: true, algorithm: :concurrently
  end
end

# ------------------------------------------
# 3. IRREVERSIBLE MIGRATIONS (Handling Rollbacks)
# ------------------------------------------
class RemoveSsnFromUsers < ActiveRecord::Migration[7.1]
  def change
    # BAD: Using `remove_column` without type/options means Rails doesn't
    # know how to recreate it if you run `rails db:rollback`.
    # remove_column :users, :ssn

    # GOOD: Provide the type so Rails knows how to roll it back.
    remove_column :users, :ssn, :string
  end
end

# Using `up` and `down` instead of `change` for complex operations
class ChangeUserStatusToInteger < ActiveRecord::Migration[7.1]
  def up
    # Execute raw SQL for complex type casting
    execute <<-SQL
      ALTER TABLE users
      ALTER COLUMN status TYPE integer USING (status::integer)
    SQL
  end

  def down
    execute <<-SQL
      ALTER TABLE users
      ALTER COLUMN status TYPE varchar USING (status::varchar)
    SQL
  end
end

# ------------------------------------------
# 4. SEPARATING DATA MIGRATIONS FROM SCHEMA MIGRATIONS
# ------------------------------------------
# BAD: Looping over records and updating them inside a DB migration.
# Why? Deployments will hang until the loop finishes. If it fails halfway,
# you have a corrupted state.

class BackfillUserTokens < ActiveRecord::Migration[7.1]
  def change
    # DANGEROUS IN ENTERPRISE:
    # User.find_each { |u| u.update(token: SecureRandom.hex) }
  end
end

# GOOD (Enterprise Pattern):
# 1. Run schema migration (Add the column).
# 2. Deploy code.
# 3. Enqueue a background job (ActiveJob/Sidekiq) to backfill the data asynchronously.
# 4. Once the job finishes, run a second migration to add the `null: false` constraint.
```

## 1. The "Expand and Contract" Pattern (Zero-Downtime Renames/Drops)

If you need to rename a column (e.g., `name` to `full_name`) or drop an active column on a table with 50 million rows, **you cannot do it in a single deployment**. If you drop `name` while old code servers are still running, your app will crash instantly.

Senior engineers use the **Expand and Contract** pattern across multiple deployments:

1. **Deployment 1 (Expand):** Add the new column (`full_name`) via migration. Update your Ruby model to write to *both* columns simultaneously, but still read from the old one.
2. **Deployment 2 (Backfill):** Run a background job to copy historical data from `name` to `full_name`.
3. **Deployment 3 (Switch):** Deploy code that reads and writes *only* to the new column `full_name`.
4. **Deployment 4 (Contract):** Run a final migration to safely drop the old `name` column.

## 2. Safe Foreign Key Constraints (`validate: false`)

When you add a foreign key constraint to an existing table, PostgreSQL automatically scans every single existing row to ensure the constraint holds true. On a massive table, **this takes an exclusive lock and causes a prolonged outage.**

To avoid locking, modern Rails lets you add the foreign key without validating existing rows immediately, and validate it later in a separate, non-blocking step:

```rb
class AddSafeForeignKeyToOrders < ActiveRecord::Migration[7.1]
  def change
    # 1. Add the foreign key, but tell Postgres NOT to scan existing rows yet
    add_reference :orders, :user, foreign_key: true, validate: false
  end
end

# In a subsequent migration (or after deployment):
class ValidateOrderUserForeignKey < ActiveRecord::Migration[7.1]
  def change
    # 2. Validates existing rows in the background (uses a weaker lock)
    validate_foreign_key :orders, :users
  end
end
```

## 3. Adding Columns with Non-Constant Defaults Safely

Even though modern PostgreSQL (11+) optimizes adding columns with constant defaults (like `default: "active"`), adding a column with a **non-constant default** (like `default: -> { 'gen_random_uuid()' }`) forces PostgreSQL to rewrite every single row in the table, locking it completely.

**The Safe Enterprise Workaround:**

1. Add the column as **nullable** with **no default**:Ruby
   ```rb
   add_column :users, :uuid, :string
   ```
2. Backfill the values asynchronously using a background batch job.
3. Once fully backfilled, alter the column to add the `null: false` constraint and default value safely.

## 🚫 The Hard Limits & "Do Not"s

- **The 15 Index Limit:** GitLab strictly enforces a maximum of **15 indexes per table**. If you hit this limit, you must remove unused indexes, combine existing ones, or use a composite index.
- **The "Do Not Touch" Tables:** Some highly accessed tables are entirely locked down from new indexes due to `LockManager LWLock` contention. A RuboCop rule (`PreventIndexCreation`) will strictly block you from adding indexes to these tables.
- **Do Not Blindly Index:** Do not just add an index for every column you filter or join on. Every index slows down `INSERT`, `UPDATE`, and `DELETE` operations.
- **Do Not Separate Code and Indexes Unnecessarily:** Whenever possible, put the application code change and the index creation/removal in the **same Merge Request**. This helps reviewers evaluate the impact without switching contexts.

## 🛑 When to AVOID Adding an Index

Before creating a new index, use `EXPLAIN ANALYZE` to check if you actually need one. You should skip adding an index if:

- **The table is too small:** If the table has fewer than 1,000 records and isn't expected to grow exponentially, a sequence scan is usually faster than an index lookup.
- **Existing indexes are "good enough":** If existing indexes already filter out enough rows to make the query performant, a new index isn't needed.
- **The write-penalty outweighs the read-benefit:** If an index saves 5ms on a `SELECT` but adds 10ms to every `INSERT/UPDATE/DELETE`, do not add it.

## 🛠️ Migration & Deployment Workflow

GitLab is very strict about *how* and *when* indexes are deployed to avoid taking down GitLab.com.

**1. Improving an existing query:**

- Use a **post-deployment migration**.
- *Warning:* If building the index concurrently will take more than 20 minutes, you must index it asynchronously instead of in a standard post-deployment migration.

**2. Adding a new/updated query (Performs fine without index):**

- Ship the index in a **post-deployment migration** in the exact same Merge Request as the application code changes.

**3. Adding a new/updated query (Times out or is very slow on GitLab.com):**

- **Option A (Two MRs):** MR #1 contains the post-deployment migration to create the index. MR #2 contains the application code. **Do not merge MR #2** until you have confirmation that MR #1's post-deployment migration actually executed on GitLab.com.
- **Option B (Feature Flag):** Put the code changes behind a feature flag in a single MR alongside the post-deployment migration. Only toggle the feature flag "on" after the migration finishes executing in production.

## 🎯 Partial Indexes (Highly Recommended)

Whenever possible, prioritize partial indexes (indexes with a `WHERE` clause) to save memory, reduce write overhead, and keep disk usage low. Use them for:

- **Nullable columns:** `WHERE column IS NOT NULL`
- **Boolean flags:** `WHERE feature_enabled = true`
- **Soft deletes:** `WHERE deleted_at IS NULL`
- **Status filters:** `WHERE status IN ('queued', 'running')`

## Avoiding Downtime in Migrations

Because running application instances and database updates happen asynchronously, direct destructive changes (like dropping or renaming columns) will crash live app processes that still expect the old schema.

Here is the quick-reference cheat sheet for GitLab's zero-downtime rules:

## 1. Dropping Columns (The 3-Release Rule)

You **cannot** drop a column in a single migration. Doing so causes running Rails processes to throw missing-column errors until their schema cache expires. It requires spreading the change across **three separate releases/MRs**:

- **Release M (Ignore):** Add `ignore_column` to the ActiveRecord model and strip out all references/validations from application code.
- **Release M+1 (Drop):** Use a post-deployment migration (with `disable_ddl_transaction!`) to physically drop the column from the database.
- **Release M+2 (Clean up):** Remove the `ignore_column` rule from the model code once enough time (`remove_after` date) has passed.

## 2. Renaming Columns (Small vs. Large Tables)

- **For Small Tables:** Use GitLab's built-in helper `rename_column_concurrently` in a regular migration, followed by cleanup in post-deployment.
- **For Large Tables:** Do **not** copy data in a single migration (it will lock the table and cause timeouts). You must use **Batched Background Migrations (BBM)** to copy data in chunks over multiple milestones, dual-write if necessary, and then drop the old column.

## 3. Golden Rules for Zero-Downtime Migrations

- **Never use standard transactions for structural locks:** Any migration that adds concurrent indexes, drops columns, or renames columns must use `disable_ddl_transaction!` to avoid holding table-wide exclusive locks.
- **Database Views Matter:** If a column is referenced by a PostgreSQL database view, you must drop/recreate the view *before* modifying or dropping the underlying column.
- **Idempotency & Reversibility:** Every migration must be safely reversible (`down` method), often guarding additions with `if_not_exists: true` to handle half-completed retries cleanly.

## De-Duplications

To take an existing table, remove duplicate rows, and add a database-level `UNIQUE` index safely.

## Milestone 1: Stop the Bleeding (Prevention)

Before you clean up old data, you must prevent *new* duplicates from being created. Rails' standard `validates :column, uniqueness: true` is **not enough** because it is susceptible to race conditions when two transactions run simultaneously.

1. **Add a non-unique index:** Add an index on the columns you want to be unique using a post-deployment migration.
2. **Add Rails validation:** Add standard `validates uniqueness` to the model.
3. **Add an Advisory Lock:** Use PostgreSQL's `pg_advisory_xact_lock` in a `before_validation` callback. This forces concurrent transactions trying to insert the same data to queue up, ensuring the standard Rails validation catches the duplicate.

```txt
class Issue < ApplicationRecord
  validates :title, uniqueness: { scope: :project_id }
  before_validation :prevent_concurrent_inserts

  private

  def prevent_concurrent_inserts
    return if project_id.nil? || title.nil?
    lock_key = ['issues', project_id, title].join('-')
    lock_expression = "hashtext(#{connection.quote(lock_key)})"
    # Blocks concurrent transactions trying to create the same title/project combo
    connection.execute("SELECT pg_advisory_xact_lock(#{lock_expression})")
  end
end
```

## Milestone 2: Cleanup and Indexing

How you do this depends on the size of the table.

**For Small Tables (< 10 million rows):**

1. **Deduplicate:** Write a post-deployment migration that iterates through the table in batches (`model.each_batch`), identifies duplicates using SQL (`COUNT(*) > 1`), and uses a `DELETE` query with a window function (`ROW_NUMBER()`) to keep only the most recent record.
2. **Swap the Index:** In the same release, run another migration to add the `UNIQUE` index concurrently, and remove the non-unique index from Milestone 1.

**For Large Tables (> 10 million rows):**

1. **Deduplicate:** You cannot do this in a single post-deployment migration because it will time out. You must write a **Batched Background Migration (BBM)** to handle the deduplication slowly over days/weeks in Sidekiq.
2. *Wait until the next milestone.*

## Milestone 3: Finalization

*(For large tables, finalize the Batched Background Migration and swap to the **`UNIQUE`** index here).*

1. **Remove the Advisory Lock:** Now that the database-level `UNIQUE` index is successfully enforcing uniqueness, the `pg_advisory_xact_lock` hack in the model is no longer needed. Remove the `prevent_concurrent_inserts` callback from the ActiveRecord model.
2. **Important Rule:** This step must happen **after a required stop** to ensure all old Rails processes (which might still be missing the unique index) have been restarted.

## Related

- [SQL: zero-downtime migrations](../../databases/sql-examples/06-zero-downtime-migrations.md)
- [SQL: partial & covering indexes](../../databases/sql-examples/02-indexing-and-query-plans.md)
