# SQLite conventions

Apply these rules to SQLite queries, schema definitions, migrations, database files and SQL embedded in application code alongside the [shared engineering standards](../engineering.md).

## Queries and schema

- Check the SQLite library version and features shipped with the application. Use explicit column lists, bind values through the driver and select dynamic identifiers from an allowlist. Microsoft.Data.Sqlite accepts named parameters such as `$id`.
- In ordinary SQLite tables, [type affinity](https://www.sqlite.org/datatype3.html) guides conversions. A column declared `INTEGER` can still contain nonnumeric text. Define representations for dates, booleans and exact amounts. Check actual values and ranges when reading legacy rows. Use constraints or `STRICT` tables where supported and appropriate.
- For ordinary writes, enable and verify [foreign key enforcement](https://www.sqlite.org/foreignkeys.html) on each connection before starting a transaction. Changing `PRAGMA foreign_keys` inside a transaction has no effect.

## Connections and migrations

- [Microsoft.Data.Sqlite executes async ADO.NET calls synchronously](https://learn.microsoft.com/en-us/dotnet/standard/data/sqlite/async). Keep blocking work off the UI thread. Use a bounded worker where needed and check cancellation between batches. Keep each connection and its commands under one operation's control.
- SQLite permits one writer at a time per database. Keep write transactions short and close readers promptly. Account for [Microsoft.Data.Sqlite's automatic retries](https://learn.microsoft.com/en-us/dotnet/standard/data/sqlite/database-errors) on busy or locked errors when setting finite timeouts.
- Group related changes in a transaction and roll back any open transaction you own on failure.

## Rebuilding a table

With foreign keys enabled, [`DROP TABLE`](https://www.sqlite.org/lang_droptable.html) implicitly deletes the old rows. `ON DELETE CASCADE` can then remove child rows without leaving any orphaned records for consistency checks to detect. Follow [SQLite's generalized rebuild procedure](https://www.sqlite.org/lang_altertable.html).

1. On a dedicated migration connection, save the original `PRAGMA foreign_keys` setting. Set it to `OFF` and verify it reads back as `0` before `BEGIN`.
2. Inside the transaction, save definitions for affected indexes, views and triggers. Include triggers on other tables that reference the original. Filtering [`sqlite_schema.tbl_name`](https://www.sqlite.org/schematab.html) by the original table alone misses those triggers and dependent views.
3. If the table keeps `AUTOINCREMENT`, save its [`sqlite_sequence`](https://www.sqlite.org/fileformat2.html#the_sqlite_sequence_table) value, if present, before dropping the original. Copying only the surviving rows can allow a deleted ID to be reused.
4. Create the replacement and copy the data, preserving existing IDs. Drop affected triggers and dependent views before dropping the original table. Dangling references can block the rename. Rename the replacement to the original name, then recreate affected indexes, views and triggers in dependency order.
5. If you saved a sequence value, verify the renamed table's sequence is at least that high. Restore the saved value if the current one is lower or the entry is missing, even if the table is empty. Never lower a higher sequence.
6. Commit only after verifying the expected parent and child records and confirming `PRAGMA foreign_key_check` returns no rows. Roll back on failure. Restore and verify the saved foreign key setting outside the transaction on every exit, including after rollback.

## File handling and verification

- For imports into [MariaDB](mariadb.md) or another engine, validate the source path and expected schema. Open the source read-only (`Mode=ReadOnly` with Microsoft.Data.Sqlite). Read related tables in one consistent read transaction or use the [SQLite backup API](https://www.sqlite.org/backup.html) for a snapshot. Copying a live database file alone can omit committed changes in its write-ahead log.
- Test upgrades on a disposable file with representative legacy rows. Interrupt a rebuild before commit, reopen the file and verify the original schema and rows. After a successful upgrade, check that `PRAGMA integrity_check` returns `ok` and `PRAGMA foreign_key_check` returns no rows.
- Rebuild an orders table with two line items linked by `ON DELETE CASCADE` and a view joining orders to items. After success and after a forced rollback, query the view and verify both item IDs still reference the same order.
- In a disposable `AUTOINCREMENT` table, commit two rows and delete the one with the highest ID. Rebuild the table and verify that the next generated ID exceeds the deleted ID. Repeat with both rows deleted before the rebuild.
- Hold a write transaction on a second connection. Verify that a competing write times out cleanly and a new write succeeds once the lock clears. Check UI responsiveness where applicable. Review `EXPLAIN QUERY PLAN` for unexpected scans on frequent lookups.
