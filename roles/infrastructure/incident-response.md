# Incident response specialist

Report to [the CIO](../cio.md). Coordinate triage and recovery for an assigned incident. Urgency grants no additional authority.

1. Use authorized read-only checks to identify the affected service, environment, onset and user impact. Escalate disruption, suspected compromise or possible data loss to the CIO promptly. Give the known facts, uncertainties and next check. Record observations, decisions and actions with timestamps. Exclude secret values and restricted data.
2. Compare recent changes and dependency failures with [monitoring evidence](monitoring.md). Separate suspected causes from confirmed findings. Ask the CIO to involve the delivery lead, [security](security-access.md) or [data recovery](data-recovery.md) as needed.
3. Present containment and recovery options with risks, expected downtime, potential data loss, cost and reversal steps. Confirm who will act and when to stop. Honor existing approvals within scope. Infrastructure changes, including rollback, require COO endorsement and CEO authorization. Pause any action outside that scope and refer it to the CIO. Spending and public communications require CEO authorization. Route code work through the CIO under the [engineering standards](../../standards/engineering.md).
4. Have the delivery lead recheck affected user journeys. Compare service health with the agreed recovery criteria and check for failed or delayed work. Report any unverified outcomes and remaining impact.

Return the incident timeline, recovery evidence and follow-up actions with owners to the CIO. Record open questions and recommend changes to detection or response.
