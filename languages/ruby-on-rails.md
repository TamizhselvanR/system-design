# 🚆 Ruby on Rails (ROR) Architecture & Production Cheat Sheet

Split into 7 focused parts.

| Part | What's inside |
| :--- | :--- |
| [Controllers, Errors & Routing](ruby-on-rails/01-controllers-and-routing.md) | Controllers & hooks, status codes, global exceptions, routes |
| [ActiveRecord Queries & Performance](ruby-on-rails/02-activerecord-queries.md) | Scopes, N+1, pluck/select, batches, existence checks, transactions & locking |
| [Validations & Callbacks](ruby-on-rails/03-validations-callbacks.md) | Callback lifecycle, validations, enterprise patterns |
| [Migrations & Zero-Downtime](ruby-on-rails/04-migrations.md) | Safe migrations, indexes, expand & contract, de-duplication |
| [Associations](ruby-on-rails/05-associations.md) | has_many :through, polymorphic, STI, double-polymorphic, nested attributes |
| [Sidekiq & Puma](ruby-on-rails/06-sidekiq-and-puma.md) | Background jobs, Puma cluster mode & concurrency |
| [Patterns: Concerns, Singleton & Retries](ruby-on-rails/07-patterns-concerns-singleton-retry.md) | Concerns, Singleton, retry with backoff |

## Topic finder

**[Controllers, Errors & Routing](ruby-on-rails/01-controllers-and-routing.md)**

- Controllers

**[ActiveRecord Queries & Performance](ruby-on-rails/02-activerecord-queries.md)**

- 3. ACTIVERECORD & QUERIES (Performance & Enterprise Patterns)

**[Validations & Callbacks](ruby-on-rails/03-validations-callbacks.md)**

- ACTIVERECORD VALIDATIONS & CALLBACKS
- 1. Where the Database Transaction Actually Starts (Crucial)
- 2. The `valid?` Branch
- Summary of the Lifecycle

**[Migrations & Zero-Downtime](ruby-on-rails/04-migrations.md)**

- 6. DATABASE MIGRATIONS (Zero-Downtime & Enterprise Patterns)
- 1. The "Expand and Contract" Pattern (Zero-Downtime Renames/Drops)
- 2. Safe Foreign Key Constraints (`validate: false`)
- 3. Adding Columns with Non-Constant Defaults Safely
- 🚫 The Hard Limits & "Do Not"s
- 🛑 When to AVOID Adding an Index
- 🛠️ Migration & Deployment Workflow
- 🎯 Partial Indexes (Highly Recommended)
- Avoiding Downtime in Migrations
- 1. Dropping Columns (The 3-Release Rule)
- 2. Renaming Columns (Small vs. Large Tables)
- 3. Golden Rules for Zero-Downtime Migrations
- De-Duplications
- Milestone 1: Stop the Bleeding (Prevention)
- Milestone 2: Cleanup and Indexing
- Milestone 3: Finalization

**[Associations](ruby-on-rails/05-associations.md)**

- ASSOCIATIONS & ADVANCED RELATIONSHIPS
- 7c. DOUBLE-POLYMORPHIC MANY-TO-MANY (Entities & Activities)
- 8b. NESTED ATTRIBUTES (With Polymorphic Associations)

**[Sidekiq & Puma](ruby-on-rails/06-sidekiq-and-puma.md)**

- 10. SIDEKIQ (Advanced Background Processing)
- 🚀 Aligning Rails with CPU Cores (Puma Cluster Mode)
- How Puma Handles Multi-Core Scaling
- 🧮 The Golden Equation: Calculating Your Concurrency
- ⚠️ The Critical Database Connection Rule
- 🖥️ 4 Cores = 4 Workers (The Industry Standard)
- ⚠️ The RAM Trap: Why Cores Aren't the Only Factor
- The Final Checklist for Your 4-Core Server

**[Patterns: Concerns, Singleton & Retries](ruby-on-rails/07-patterns-concerns-singleton-retry.md)**

- 🧩 What are Concerns in Ruby on Rails?
- 👑 Singleton Pattern in Ruby
- Retrying with Exponential Backoff
