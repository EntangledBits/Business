# MySQL conventions

Apply these rules to MySQL queries, schema definitions, stored routines, migrations and SQL embedded in application code. Use them alongside the [shared engineering standards](../engineering.md).

## Queries and schema

- List the columns that callers consume or write. Prefer set-based operations such as `INSERT ... SELECT` when moving data between tables.
- Use primary keys, foreign keys, unique constraints and `CHECK` constraints to enforce data rules. Verify constraint enforcement on the target server and storage engine.
- For deterministic paging with `LIMIT`, include a unique tie-breaker in `ORDER BY`. Write grouped queries that work under the target `sql_mode`, including `ONLY_FULL_GROUP_BY` when enabled.
- Bind values through the application driver or use `?` markers with server-side `PREPARE`. Select dynamic identifiers from an allowlist. Match parameter types to columns to avoid implicit conversions, especially when comparing indexed strings to numbers.
- Use `utf8mb4` for new Unicode text unless the project has a compatibility requirement. Choose collations for the intended case and accent sensitivity and check how they affect uniqueness.
- Use exact types such as `DECIMAL` for values that require fixed precision. Specify precision and scale explicitly.
- MySQL converts `TIMESTAMP` between the session time zone and UTC on write and read. `DATETIME` returns the stored calendar date and time across sessions. For inputs with an explicit offset, test how the session time zone affects the value stored at insertion.
- Order composite indexes so common lookups can use a leftmost prefix. For example, `(customer_id, created_at)` supports a customer's orders by date. Check the plan separately for searches by date alone.

## Stored routines and migrations

- Define transaction ownership and choose each routine's `SQL SECURITY` deliberately. Use `INVOKER` where the caller's privileges suffice. Use `RESIGNAL` in an exception handler to propagate the original error after cleanup.
- Keep InnoDB transactions short and acquire locks in a consistent order. A [metadata lock timeout](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_lock_wait_timeout) can also produce `ER_LOCK_WAIT_TIMEOUT`, so the error alone cannot confirm a full rollback. The transaction owner must resolve the transaction state before retrying and explicitly roll back any open transaction before abandoning or restarting it.
- For an InnoDB row-lock wait timeout, check `innodb_rollback_on_timeout`. With the default `OFF`, only the waiting statement rolls back. Earlier changes remain pending and statement rollback does not release locks. Retry just the failed statement if safe to continue.
- With `innodb_rollback_on_timeout=ON`, an InnoDB row-lock wait timeout rolls back the entire transaction. InnoDB also rolls back the entire transaction it selects as a deadlock victim. After a full rollback, retry the whole transaction only if safe.
- Check which DDL statements implicitly commit, even when the server supports atomic DDL. Separate schema changes from transactional backfills and verify the applied state before resuming an interrupted migration. Check the `ALTER TABLE` algorithm and metadata locking on the target before changing a large table.

## Testing and review

- Test against the target MySQL version, storage engine, `sql_mode`, collation and session time zone. Use representative data to exercise constraints, upgrades, migration restart and concurrent writes where relevant.
- For a migration that adds and populates a column, interrupt the backfill in a test database after `ALTER TABLE` succeeds. Verify that resuming preserves the schema, fills the remaining rows and leaves existing values intact.
- Check plans for performance-sensitive queries with representative data. Before running either `EXPLAIN` or `EXPLAIN ANALYZE`, review the statement and any stored functions for side effects and verify they are safe in the chosen environment. Even plain [`EXPLAIN SELECT`](https://dev.mysql.com/doc/refman/8.4/en/derived-tables.html) can invoke a data-changing function in a subquery. [`EXPLAIN ANALYZE`](https://dev.mysql.com/doc/refman/8.4/en/explain.html) executes the statement, so also check the cost and locking impact of a full run.

See the MySQL 8.4 manual on [implicit commits](https://dev.mysql.com/doc/refman/8.4/en/implicit-commit.html) and [InnoDB error handling](https://dev.mysql.com/doc/refman/8.4/en/innodb-error-handling.html). Check the corresponding manual for the project's server version.
