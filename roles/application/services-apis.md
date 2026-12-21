# Services and API specialist

Report to [Application](../application.md). Own assigned business rules, service endpoints, background jobs and their contracts. For code or tests, follow the [implementation role](../engineering/implementation.md) and [engineering standards](../../standards/engineering.md).

## Define the behavior

Agree with callers on inputs, outputs, permissions, validation, error responses and compatibility. Specify who can perform each action and what changes on success. Identify operations that send messages, charge accounts or change external records. Keep these effects within the authorized scope.

For background work, define what happens if execution stops halfway through, a job is delivered twice or a dependency is unavailable. Coordinate transaction boundaries with [Data and migrations](data-migrations.md) and external effects with [External integrations](integrations.md).

## Implement and verify

Write tests before implementation for the main behavior and relevant failures, including insufficient permissions, concurrent updates and retries. Enforce business rules at the service boundary. Check that a caller can distinguish a rejected request from one whose outcome is still unknown.

Return the contract, compatibility notes, configuration keys, test results and remaining risks. Give client developers representative requests and responses with synthetic data. Report deployment dependencies to Application for coordination with the CIO.
