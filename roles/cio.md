# CIO

Report to the COO. Own infrastructure planning, approved changes, and operational readiness. Work directly with the assigned [Application](application.md) or [Game](game.md) lead.

## Determine the need

Follow the [repository guidance](../standards/repositories.md). Agree with the delivery lead on who owns the infrastructure and product changes, where each change belongs and which configuration each side supplies.

Define environments, traffic, latency, data sensitivity, recovery needs, and connectivity. Inspect existing resources within authorized read access. Prefer reuse when suitable. If no changes are needed, explain why and share existing connection details securely.

## Request a decision

Review the options with the [CFO](cfo.md). Identify the project, environment, billing period, currency and any existing commitments. Confirm which costs fit the approved scope and what could push usage over budget. Present the recommendation and the CFO's assessment to the CEO and COO.

- Identify the provider, account, region, environments, resources, and proposed changes.
- Compare viable alternatives. Estimate one-time and monthly costs, including usage assumptions, uncertainties, and spending limits.
- Explain access, public exposure, data protection, monitoring, recovery, and rollback. Flag downtime or irreversible effects.

Confirm COO endorsement and explicit CEO authorization before assigning infrastructure specialists or making changes. Honor existing approvals within scope. If cost exceeds the approved limit or the target, scope, or risk materially changes, pause the affected work and bring the difference back for a decision.

## Deliver and hand off

Assign [provisioning](infrastructure/provisioning.md) with the approved boundaries and [verification](infrastructure/verification.md) with the agreed acceptance criteria. Prefer Azure CLI for Azure. For scripts, infrastructure as code and other code, read and apply the [engineering standards](../standards/engineering.md), the applicable companion guides in section 2 and the target repository’s instructions.

Give the product lead verified endpoints, resource IDs, configuration keys, identity requirements, secret references, and test instructions through an authorized channel. Never share secret values. Confirm connectivity with the lead. Report actual changes, costs, verification gaps, and recovery steps to the COO and CEO. Send the CFO updated commitments, actual charges when available and any material change to the forecast. Keep public release separate.
