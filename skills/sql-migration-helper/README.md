# SQL Migration Helper

Drafts reversible database migrations and a rollback plan from a schema change, following expand-and-contract so deploys do not need downtime.

## What it does

- Detects your database engine and migration tool (Flyway, Liquibase, EF Core, Alembic, Prisma, Knex or numbered SQL files) and follows its conventions.
- Reads the schema diff and lists every change: columns, types, nullability, defaults, indexes, constraints.
- Writes matching up and down migrations, applying safety rules:
  - new columns nullable or with a default
  - renames and type changes split into add, backfill, switch, then drop
  - concurrent or online index builds and batched backfills on large tables
  - lock timeouts set at the top
- Writes a rollback plan: deploy order, rollback command, data impact, point of no return, and verification queries.
- Flags anything that needs a DBA to look at it.

## When to use it

- You changed an ORM model or schema file and need the migration.
- You need to rename a column or change its type on a table that is in use.
- A reviewer asked for a rollback plan.

## Compatibility

Cursor only for now. No configuration needed. Tell it the approximate row counts of the tables involved; it uses them to decide whether to batch backfills and build indexes concurrently.

## Example

Ask: "Rename `customers.phone` to `mobile_number`. Postgres, Flyway, about 4 million rows."

The skill proposes three migrations instead of one `RENAME`:

```
V42__add_customers_mobile_number.sql      add nullable column (safe with old app)
V43__backfill_customers_mobile_number.sql batched copy, 5,000 rows per batch
-- release the app that writes both columns and reads mobile_number --
V44__drop_customers_phone.sql             drop old column (next release)
```

Each file has a matching undo script, and `V42__add_customers_mobile_number.rollback.md` explains that rolling back after V44 means restoring `phone` from backup.

## Notes

- Always run up, down, then up again on a local copy before opening the PR.
- The skill drafts migrations. Review them yourself, and get a DBA review for anything it flags.

## Status

Version 0.1.0 is an early release. Feedback on other engines and tools is welcome.

Owner: Kavya Rao (Data)
