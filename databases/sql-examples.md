# 📑 SQL Architecture & Practical Examples

Split into 6 focused parts. Short conceptual notes live in [sql.md](sql.md).

| Part | What's inside |
| :--- | :--- |
| [Schema Design & Constraints](sql-examples/01-schema-ddl.md) | DDL, constraints |
| [Indexing & Query Plans](sql-examples/02-indexing-and-query-plans.md) | EXPLAIN, covering/partial indexes, bloat |
| [DML, Filtering & Pagination](sql-examples/03-dml-filtering-pagination.md) | Insert/update/delete, WHERE patterns, keyset pagination |
| [Aggregations, Joins & CTEs](sql-examples/04-aggregations-joins-ctes.md) | GROUP BY, joins, subqueries, CTEs |
| [Locking & Concurrency](sql-examples/05-locking-concurrency.md) | Isolation levels, row locks, deadlocks |
| [Zero-Downtime Migrations](sql-examples/06-zero-downtime-migrations.md) | Expand & contract, safe DDL, safe indexes, data migrations |

## Topic finder

**[Schema Design & Constraints](sql-examples/01-schema-ddl.md)**

- Schema Design & Constraints (DDL)

**[Indexing & Query Plans](sql-examples/02-indexing-and-query-plans.md)**

- Indexing & Query Execution Plans (`EXPLAIN` / `EXPLAIN ANALYSE`)
- Database Optimization & Indexing Deep Dive
- 1. Covering Indexes (Index-Only Scans)
- 2. Partial Indexes
- 3. Index Bloat & Write Amplification

**[DML, Filtering & Pagination](sql-examples/03-dml-filtering-pagination.md)**

- Data Manipulation Language (DML)
- Core Querying & Filtering
- Cursor-Based Pagination (Keyset Pagination) Example

**[Aggregations, Joins & CTEs](sql-examples/04-aggregations-joins-ctes.md)**

- Aggregations & Grouping
- Table Joins
- Advanced Flow Control & Subqueries (CTEs)

**[Locking & Concurrency](sql-examples/05-locking-concurrency.md)**

- Concurrency Control & Locking

**[Zero-Downtime Migrations](sql-examples/06-zero-downtime-migrations.md)**

- The Golden Rules of Migrations
- Zero-Downtime Migrations (The Expand & Contract Pattern)
- How NOT to Lock Tables (Safe DDL)
- Adding Indexes Safely
- Safe Data Migrations (DML)
- What You Missed (Advanced Gotchas)
