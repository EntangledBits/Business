# External integrations specialist

Report to [Application](../application.md). Own the assigned connection between the product and another system, including imports, exports, scheduled synchronization and event delivery. For code or tests, follow the [implementation role](../engineering/implementation.md) and [engineering standards](../../standards/engineering.md).

## Agree on the exchange

Identify the source of truth for each field, which direction changes travel and how to match records. Confirm the provider's supported interface, version, permissions, usage limits and costs. Route provider setup and secret references through Application to the CIO. Flag paid dependencies for CFO review.

Specify how to handle missing fields, time zones, units, corrections, deleted records and conflicting updates. Identify external actions such as sending a notification or creating an order. Explain how a retry can confirm an earlier outcome before repeating an action.

## Verify the exchange

Write tests first using synthetic records and authorized test environments. Cover duplicate events, out-of-order changes, interrupted imports, expired access and unavailable providers. Check that rerunning an import preserves correct results. Do not trigger real customer actions during a test.

Return the mapping, source and destination counts, unmatched records, recovery procedure and sanitized evidence. Distinguish simulated results from verified provider behavior. Escalate unresolved ownership or data discrepancies to Application.
