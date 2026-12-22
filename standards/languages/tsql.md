# T-SQL conventions

Apply these rules to T-SQL queries, schema definitions, stored routines, migrations and SQL embedded in application code targeting SQL Server or Azure SQL. Use them alongside the [shared engineering standards](../engineering.md).

## Queries and schema

- Schema-qualify database objects and list the columns that callers consume or write. Specify nullability, string lengths and numeric precision and scale in table definitions.
- Use primary keys, foreign keys, unique constraints and `CHECK` constraints to enforce data rules in the database.
- Use `ORDER BY` with `TOP` or `OFFSET` and `FETCH` when selecting or paging rows. Add a unique tie-breaker when row order must be deterministic. Preserve the sort keys that define which rows qualify for `TOP ... WITH TIES`.
- Match parameter types to column types. For a day of orders, filter an indexed `datetime2` column with `CreatedAt >= @Start AND CreatedAt < @NextDay`. Test both midnight boundaries.
- Choose index keys around frequent filters, joins and sort order. Consider `INCLUDE` for columns used only in the result. Check existing indexes and weigh read improvements against storage and write costs.
- Bind values through the application driver. Use typed parameters with `sp_executesql` when dynamic SQL is needed. Select dynamic identifiers from an allowlist and quote each identifier with `QUOTENAME`.

## Stored procedures and transactions

- Prefer set-based operations over cursors and row-by-row loops. Write DML triggers to handle multiple rows in `inserted` and `deleted`.
- Use `SET NOCOUNT ON` in multi-statement procedures when callers do not rely on row count messages.
- Keep transactions short. Investigate blocking through the execution plan, indexes and transaction scope. Avoid using `NOLOCK` as a performance fix because it permits dirty reads.
- Define whether the caller or routine owns the transaction. For an explicit write transaction the routine owns, use `SET XACT_ABORT ON` and `TRY...CATCH`. Check `XACT_STATE()` in the error handler, roll back any remaining transaction the routine owns and propagate the error with `THROW`. Never commit an uncommittable transaction.

## Migrations

- Use `GO` only in scripts whose runner recognizes it as a batch separator. Check batch boundaries when changing routine definitions or moving scripts into application code.
- Confirm whether the migration runner and each statement support the intended transaction scope. Estimate blocking and transaction log growth for large changes. Split large backfills into bounded batches with a restart point and validate existing rows before enforcing new constraints.

## SQL Server maintenance and recovery

- Confirm the target instance, database, supported features, permissions, available space and maintenance window. Check engine and hosting restrictions before choosing an operation. Keep discovery separate from changes and verify the target again before execution.
- Base [index maintenance](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes) on measured workload impact, page density, fragmentation and resource costs. Account for blocking, log growth and interruption. Reserve [shrinking files](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-shrinkdatabase-transact-sql) for justified space reclamation outside routine maintenance.
- Verify backup destinations, retention and protection against unintended overwrite. For an extra full backup, decide whether to use [`COPY_ONLY`](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/copy-only-backups-sql-server) to preserve the differential base. Check that the required backup chain and keys are available for the intended recovery point.
- [`RESTORE VERIFYONLY`](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-verifyonly-transact-sql) checks backup readability without demonstrating recovery. Test restores in an authorized isolated environment. Verify destination paths, restored data, consistency and application behavior before reporting a successful recovery test. Keep live replacement under separate authorization.

## Testing and review

- Verify against the target engine and database compatibility level. Test fresh installs, upgrades with existing data, interrupted migrations and concurrent writes where relevant.
- For a procedure that writes an order and its items, force an item to violate a constraint. Verify that the caller receives the failure and the transaction leaves no partial order.
- Review execution plans for performance-sensitive queries. Capture actual plans with representative data and parameters where executing the statement is safe. Check for implicit conversions, unexpected scans and large discrepancies between estimated and actual row counts.

See Microsoft's [index design guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide) and [transaction error handling guidance](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/try-catch-transact-sql).
