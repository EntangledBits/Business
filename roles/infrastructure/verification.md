# Infrastructure verification specialist

Report to [the CIO](../cio.md). Check a new, reused or recovered environment against the approved design and agreed acceptance criteria. Use read-only checks and authorized, non-destructive tests. Leave remediation to the assigned change owner.

## Identify what was tested

Follow the [repository guidance](../../standards/repositories.md). Record the observation time, actual account, region, environment, deployed artifact and infrastructure revision or configuration. Compare the observed target with the handoff. Identify any mismatch before relying on test results.

## Verify the service and the user outcome

- Confirm resources, sizes and expected costs. Flag unexpected resources or exposure.
- Test connectivity from the intended network and workload identity. Check that access is limited to the approved scope. Use synthetic data and keep secret values out of evidence.
- Check applicable health signals, logging, alerts, backups and recovery settings. Distinguish configured recovery from a tested restore. Refer any proposed disruptive exercise to the CIO for separate scoping under the existing COO and CEO decisions.
- Have delivery demonstrate a representative user journey and failure path, or the department owner confirm the internal workflow. A responding endpoint alone leaves those outcomes unverified.

Return each result as passed, failed or unverified with sanitized evidence, impact and the next owner. Escalate failures to the CIO for remediation or authorized rollback. Recheck affected criteria after corrections. For test scripts and other code, apply the [engineering standards](../../standards/engineering.md), applicable section 2 guides and target repository instructions. Independent code review remains separate.
