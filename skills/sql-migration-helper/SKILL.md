---
name: sql-migration-helper
description: Use when the user changes a database schema or model and needs a migration, or asks for a rollback plan. Drafts reversible up/down migrations from a schema diff and writes a rollback plan that is safe for zero-downtime deploys.
---

# SQL Migration Helper

Turn a schema change into a migration that can be applied and reversed safely while the previous app version is still running.

## 1. Understand the change

1. Identify the database engine (PostgreSQL, SQL Server, MySQL) and the migration tool already in the repo: Flyway (`V<n>__name.sql`), Liquibase, EF Core, Alembic, Prisma, Knex, or plain numbered SQL files. Follow its conventions and naming exactly.
2. Get the schema diff: compare the model or schema file against the last migration, or use the diff the user gives you. List each change: table, column, type, nullability, default, index, constraint.
3. Ask for approximate row counts of affected tables if not known. Size decides the approach.

## 2. Apply the safety rules

- **Additive first.** New columns are nullable or have a constant default. Never add a `NOT NULL` column without a default to a table with data.
- **Expand, then contract.** Renames and type changes become: add new column, backfill, switch the app, drop old column in a later release. Never rename in place.
- **Drops come last.** Drop columns or tables only in a separate migration after the app no longer reads them. Before dropping, copy data you may need to a backup table if the user agrees.
- **Big tables.** Over about one million rows: create indexes concurrently (`CREATE INDEX CONCURRENTLY` in PostgreSQL, `ONLINE = ON` in SQL Server), backfill in batches of 1,000 to 10,000 rows, and avoid long-held locks. Note that concurrent index builds cannot run inside a transaction.
- **Constraints.** Add foreign keys and checks as `NOT VALID`, then `VALIDATE CONSTRAINT` separately (PostgreSQL), or the engine's equivalent.
- **No data loss in down.** If a down migration would destroy data written after the up ran, say so in a comment and in the rollback plan.

## 3. Write the migration

- Produce matching up and down steps in the tool's format. Each down undoes exactly its up, in reverse order.
- One logical change per migration. Split expand and contract steps into separate files.
- Set a lock timeout at the top where supported (`SET lock_timeout = '5s';`).
- Add a short header comment: purpose, ticket if given, and whether it is safe to run while the old app version is live.

## 4. Write the rollback plan

Add it to the PR description or as `<migration-name>.rollback.md` next to the migration, using this outline:

1. **Deploy order:** migration before or after the app release, and why.
2. **How to roll back:** the exact command for the tool (for example `flyway undo`, `alembic downgrade -1`, `dotnet ef database update <previous>`).
3. **Data impact:** what is lost or must be restored if rolled back.
4. **Point of no return:** the step after which rollback means restore from backup.
5. **Verification:** queries to confirm the change applied, such as row counts and a check that the index exists.

## 5. Hand over

List the files created, flag anything that needs a DBA review (large backfills, locks on hot tables, drops), and suggest running up, down, then up again against a local copy of the database before opening the PR.
