# MariaDB conventions

Apply these rules to MariaDB queries, schema definitions, stored routines, migrations, imports and SQL embedded in application code alongside the [shared engineering standards](../engineering.md). Select the dialect by server. MySqlConnector supports both MariaDB and [MySQL](mysql.md).

## Queries and schema

- Check the target MariaDB version, storage engine and session `sql_mode`. Verify that the engine enforces the intended keys and constraints. Use a transactional engine such as InnoDB for writes that must roll back together.
- List the columns read or written. Bind values through the driver and choose dynamic identifiers from an allowlist. Use a unique tie-breaker for ordered batches.
- Choose a character set and collation that preserve the required text and uniqueness rules. Check for keys that compare equal under the destination collation before importing. Specify precision and scale for `DECIMAL` and verify timestamp conversions in the target session time zone.
- Use [`ON DUPLICATE KEY UPDATE`](https://mariadb.com/docs/server/reference/sql-statements/data-manipulation/inserting-loading-data/insert-on-duplicate-key-update) only when the intended row is unambiguous. If several unique indexes match, MariaDB uses the first match. Resolve conflicts between different rows explicitly.

## Transactions and migrations

- With MySqlConnector in C#, await each operation before reusing its connection. Close the reader before issuing another command on that connection. Set [`MySqlCommand.Transaction`](https://mysqlconnector.net/troubleshooting/transaction-usage/) to the connection's active transaction.
- Define whether the caller or routine owns the transaction. An InnoDB lock wait timeout can leave earlier writes pending. Roll back any remaining transaction you own before restarting it. If the connection fails during commit, check the recorded outcome before replaying writes.
- Separate transactional backfills from [statements that implicitly commit](https://mariadb.com/docs/server/reference/sql-statements/transactions/sql-statements-that-cause-an-implicit-commit). Even a failed `ALTER TABLE` can commit earlier writes. Check locking and rebuild costs, verify the applied schema on restart and plan recovery for changes that rollback cannot undo.

## Imports and verification

- For imports from [SQLite](sqlite.md) or another engine, validate the source snapshot and map keys, nulls, dates and numeric ranges explicitly. Check warnings for truncation or coercion. Stop on invalid conversions unless the import defines how to isolate and report rejected rows.
- Use a single transaction for an atomic import or stage large loads until validated. For resumable batches, commit each checkpoint with its rows. Reconcile keys, counts, relationships and relevant totals before switching readers. Keep the source intact through verification.
- Test fresh installs and upgrades on the target MariaDB version with synthetic data. For a resumable import, force a constraint failure midway through the second batch. Verify that only the first batch and its checkpoint persist. Correct the test input and resume. Check for missing, duplicate or orphaned rows.
- Review plans for costly queries with representative data in a safe environment. MariaDB's [`ANALYZE`](https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/analyze-and-explain-statements/analyze-statement) executes the statement, including writes.
