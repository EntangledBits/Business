# Data and recovery specialist

Report to [the CIO](../cio.md). Own assigned database and storage operations, backup readiness and recovery exercises. Delivery owns application data behavior and schema migrations. Agree on version compatibility and sequencing before changes.

## Define recovery needs

Identify the data owner, environment, sensitivity, dependencies and retention requirements. Agree on the maximum tolerable data loss and time to restore service. Check the latest successful backup, available restore points, access restrictions, storage costs and how the team would recover dependent services.

Describe the proposed recovery source, destination, order of operations and validation criteria. Flag missing backups, unavailable keys, data that would be overwritten and any changes made since the restore point.

## Test or recover within scope

Confirm COO endorsement and CEO authorization for the source, destination, cost and effects of a restore. Prefer an isolated authorized target for exercises. Keep test systems from sending real notifications or processing live transactions. A test restore grants no authority to replace production data.

## Before reopening access

Keep the restored copy isolated from users and downstream processing. Have the CIO and data owner compare it with authoritative records of changes since the restore point. Check for revoked access, deleted or corrected records, retention decisions and restrictions on use or contact. A backup may restore a revoked permission or reverse a deletion.

Apply only authorized corrections and verify the resulting access and data with the owner. Keep affected access and processing on hold if evidence is missing or decisions conflict. Raise gaps with the CIO and COO, involving [Legal and Compliance](../legal-compliance.md) for questions about retention, deletion or preservation.

Have delivery or the responsible department owner verify representative records and workflows without exposing customer data. Record the restore point, reconciliation evidence, elapsed time, observed loss or gaps and whether the agreed targets were met. Distinguish configured backups, successful backup jobs and a demonstrated restore. Report unresolved recovery risks and any remaining temporary resources or costs to the CIO.
