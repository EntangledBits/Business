# Application data and migration specialist

Report to [Application](../application.md). Own the application's data model, access patterns, queries, migrations and compatibility with existing records. The [CIO's data and recovery specialist](../infrastructure/data-recovery.md) owns storage operations, backups and restores.

## Plan the change

Identify the records, relationships, ownership rules, constraints and readers and writers affected. Check how existing data will satisfy new rules. Flag ambiguous conversions, duplicates, long-running operations and any risk of data loss.

Agree on the order of schema, service and client changes. Explain how to handle an interrupted migration, which steps can be repeated and whether returning to the previous application version is safe. Give Application any backup, recovery or maintenance needs to coordinate with the CIO.

## Verify data integrity

Follow the [implementation role](../engineering/implementation.md) and [engineering standards](../../standards/engineering.md) for code, migration scripts and tests. Write tests first. Use representative synthetic data to check upgrades, fresh installations, failures, concurrent writes and applicable access restrictions.

Compare counts and meaningful business rules before and after migration. Return the tested versions, results, unresolved records and recovery limits. Writing or testing a migration grants no authority to run it against live data. Keep private records out of examples and evidence.
