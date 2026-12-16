---
name: query-performance-reviewer
description: Use when reviewing database code, when an endpoint is slow, or when the user asks about N+1 queries, missing indexes or a slow report. Reads the queries, explains what the planner will do, and proposes indexes with their write cost.
---

# Query Performance Reviewer

Review database access in the changed code. Every finding needs evidence — the query, what the planner does with it, and the row counts. A guess about performance is worse than no claim.

## 1. Collect the queries

1. From the diff, find raw SQL, query builder chains and ORM calls.
2. For ORM code, get the SQL it actually emits. Turn on query logging rather than reconstructing it by hand:
   - Django: `django.db.connection.queries`, or `assertNumQueries` in a test.
   - SQLAlchemy: `echo=True`.
   - Prisma: `log: ['query']`.
   - Hibernate: `show_sql`, plus `generate_statistics` for the counts.
3. Note where each query runs: inside a loop, inside a request handler, in a nightly job. The same query is a different problem in each.

## 2. The patterns that cause most of it

### N+1

A list is fetched, then a related object is fetched per row. Look for a query inside a loop, or a lazy relation touched during serialisation or in a template.

Fix by fetching the relation with the parent: `select_related`/`prefetch_related`, `joinedload`/`selectinload`, `include`, `JOIN FETCH`. Confirm it worked by counting queries in a test, not by reading the code — `assertNumQueries(2)` is the regression guard that stops it coming back.

### Missing index

For each query, identify the columns in `WHERE`, `JOIN ... ON`, `ORDER BY` and `GROUP BY`. Run `EXPLAIN` (`EXPLAIN ANALYZE` where you can) and read the access path. A sequential scan over a large table, or a filter removing most rows after reading them all, means the index is missing or unusable.

Composite index column order: equality columns first, then the range column, then the sort column. An index on `(status, created_at)` serves `WHERE status = ? ORDER BY created_at` — one on `(created_at, status)` does not.

### Index that exists but cannot be used

Flag these specifically, because the index looks right and does nothing:

- A function or cast on the indexed column: `WHERE DATE(created_at) = ?` — rewrite as a range, or add an expression index.
- A leading wildcard: `LIKE '%foo'`.
- A type mismatch between the column and the parameter.
- `OR` across columns where no single index covers both.

### Over-fetching

`SELECT *` where a few columns are needed, especially with a large text or JSON column. Pagination with a large `OFFSET`, which reads and discards every skipped row — propose keyset pagination instead. Counting with `COUNT(*)` on a big table for a UI that only needs "more than 100".

### Transactions and locking

Long transactions that span a network call. Updates to a hot row from several workers. Missing `ORDER BY` on a paginated query, which makes results unstable across pages rather than slow.

## 3. Propose indexes honestly

Every index costs write throughput and storage. For each one, state:

- The query it serves, and the planner change: scan type before and after, with the `EXPLAIN` lines.
- The table's row count and the selectivity of the indexed columns. An index on a two-value boolean over a billion rows will not be used.
- The write cost: how many inserts and updates per day hit this table.
- Whether an existing index already covers it as a prefix — do not add `(a, b)` when `(a, b, c)` exists.
- `CREATE INDEX CONCURRENTLY` for Postgres on a live table, and the fact that it cannot run inside a transaction.

## 4. Report

Order by measured impact, not by how interesting the finding is.

```
N+1   src/orders/serializers.py:42
  Serialising 50 orders issues 51 queries (1 + 50 customer lookups).
  Fix:   .select_related('customer') on the queryset
  Guard: assertNumQueries(2) in test_order_list
  After: 2 queries, 310ms → 24ms locally

Index  orders(status, created_at)
  Query: WHERE status = 'pending' ORDER BY created_at DESC LIMIT 20
  Now:   Seq Scan, 2.1M rows, 840ms
  After: Index Scan, 20 rows, 3ms
  Cost:  ~12k inserts/day on this table; one more index to maintain
```

## 5. Say what you could not measure

If you could not connect to a database with realistic data, say so. Row counts from a development database with 40 rows prove nothing about production. Mark those findings as unverified rather than quoting a number you did not get.
