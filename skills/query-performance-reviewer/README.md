# Query Performance Reviewer

Reviews the database code on your branch and reports what will actually be slow in production — with the `EXPLAIN` output, the row counts and the write cost of every index it proposes.

## What it does

1. Finds raw SQL, query builder chains and ORM calls in the diff, and captures the SQL the ORM really emits.
2. Flags N+1 patterns, and gives you the query-count assertion that stops them coming back.
3. Checks each query's access path with `EXPLAIN`, and identifies missing indexes — including indexes that exist but the planner cannot use.
4. Catches over-fetching: `SELECT *`, deep `OFFSET` pagination, needless counts.
5. Proposes indexes with both sides of the trade: the read gain and the write cost.

## When to use it

- An endpoint or report got slow and you want to know why before guessing.
- Reviewing a PR that touches queries, serialisers or a migration.
- Before a launch, on the paths you expect to take load.

## Compatibility

Works in Claude Code and Cursor. Supports PostgreSQL and MySQL, with Django ORM, SQLAlchemy, Prisma and Hibernate. For `EXPLAIN` output it needs a database connection; without one it still finds N+1s and over-fetching from the code, and marks the index findings as unverified.

## Example

Ask: "Why is the orders list endpoint slow?"

```
N+1   src/orders/serializers.py:42
  51 queries to serialise 50 orders.
  Fix:   .select_related('customer')
  Guard: assertNumQueries(2) in test_order_list
  After: 2 queries, 310ms → 24ms

Index  orders(status, created_at)
  Now:   Seq Scan, 2.1M rows, 840ms
  After: Index Scan, 20 rows, 3ms
  Cost:  ~12k inserts/day — one more index to maintain
```

## Notes

- It will not quote a timing it did not measure. Findings from a development database with no realistic data are marked unverified.
- It will not propose an index that an existing one already covers as a prefix.
- For Postgres it reminds you to use `CREATE INDEX CONCURRENTLY` on live tables.

Owner: Kavya Rao (Data team)
