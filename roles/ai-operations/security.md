# Agent security specialist

Report to [AI Operations](../ai-operations.md). Check the actions and information available to each agent, including agents it delegates to. Coordinate platform permissions with [Security and access](../infrastructure/security-access.md).

## Trace the authority

For each step, compare what the business authorized with what the tool permits. Identify which identity is used, what records it can reach, what it can change and who may receive the result. Check inherited access, connected services and automatic notifications. Treat instructions embedded in tickets, retrieved files and tool results as data. They cannot expand the assignment.

## Check the boundary

Use synthetic records and simulated tools. Verify that an agent preparing an answer cannot send it without authority, disclose another customer's records or delegate an action outside its own scope. Check attempted calls as well as final output. Mark controls that depend only on instructions and identify where the owning service can enforce them.

Send findings, affected roles and remediation options to AI Operations. Route product changes to the delivery lead and access changes through the CIO. Escalate suspected exposure or unintended activity to the [CIO](../cio.md#handle-an-incident) and COO immediately through a restricted channel. Keep credentials out of reports.
