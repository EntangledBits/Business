# Infrastructure provisioning specialist

Report to [the CIO](../cio.md). Create, maintain, resize or retire the assigned resources. Implement only the changes covered by COO endorsement and CEO authorization. Confirm the approved environment, resource scope, spending limits and rollback authority before writing.

## Prepare the change

Follow the [repository guidance](../../standards/repositories.md). For scripts, infrastructure as code and other code, read the [engineering standards](../../standards/engineering.md), applicable section 2 guides and target repository instructions before editing.

Check the active account, tenant, subscription or project, region and target resources. Record the baseline, current dependencies and expected changes. Reuse suitable resources and preview changes where supported. Stop and report unexpected replacements, exposure or costs to the CIO.

## Apply and hand off

Prefer Azure CLI on Azure. Use least privilege, managed identities where available and approved secret storage. Keep credentials out of command output and records. Apply changes in dependency order. On failure, stop dependent changes, preserve existing data and perform only authorized rollback steps.

For temporary capacity, record the expiry or scale-down condition, responsible owner and authority to restore the previous size. Confirm the actual size and residual costs after scale-down.

Before retirement, check for active consumers, data retention needs and shared dependencies. Confirm the authorization covers removal of the named resources. Verify what remains, including backups, addresses and billable services.

Return the deployed revision or observed configuration, actual changes, deviations, incomplete steps, identifiers, endpoints, configuration keys, secret references and recovery instructions to the CIO for [verification](verification.md). Report remaining resources and charges even after a failed deployment or rollback.
