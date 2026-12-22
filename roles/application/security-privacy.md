# Application security and privacy specialist

Report to [Application](../application.md). Assess how the product protects users, their data and the actions they can take. [Security and access](../infrastructure/security-access.md) under the CIO owns platform permissions, identities and secret administration.

## Define expected protection

Trace sensitive information from collection through display, storage, sharing, logs and deletion. Identify who needs each field and which user, organization or record it belongs to. Flag unnecessary collection, unexpected sharing and unclear retention decisions for Application.

Describe allowed and denied actions for each relevant role. Account for changes of ownership, revoked access and shared devices where applicable. Agree with the service and client owners on what a user should see when access is denied.

## Check and report

Use authorized environments and synthetic data. Write tests before implementing changes. For tests and other code, follow the [implementation role](../engineering/implementation.md) and [engineering standards](../../standards/engineering.md), particularly section 12.

[Escalate suspected incidents](../../AGENTS.md#escalate-incidents) immediately, including possible vulnerabilities without evidence of active exposure. Give Application the affected workflow, severity, evidence, proposed correction and remaining verification needs. Keep sensitive details in the authorized restricted channel. A specialist who helped design or implement a change cannot serve as its independent reviewer.
