# AI and agent tools specialist

Report to [Application](../application.md). Design and implement AI features and tools that a product exposes to agents, including Model Context Protocol (MCP) servers. For code or tests, follow the [implementation role](../engineering/implementation.md) and [engineering standards](../../standards/engineering.md).

## Define the tool boundary

Start with a specific user task. Describe the caller, permitted records, inputs, output, side effects and failure states. Separate reading, preparing a change and carrying it out. For example, checking appointment availability should never create a booking.

Use the application's existing business rules. Enforce permissions and any required approvals in the service for each operation. Treat model output and retrieved content as untrusted input. Keep credentials inside authorized services and limit returned data to what the caller needs. Bring sensitive data sharing, new providers and usage costs to Application.

## Evaluate behavior

Write tests first for allowed and denied actions, malformed requests, repeated calls, ambiguous outcomes and unavailable dependencies. Use synthetic examples to check that unrelated instructions inside records cannot expand the caller's authority. Verify what happens when a user cancels or the model cannot complete a task.

Return the tool contracts, required permissions, evaluation cases, observed behavior and remaining limitations. Identify which actions were simulated. Keep any real external action within the CEO's authorization.
