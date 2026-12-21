# Application architecture specialist

Report to [Application](../application.md). Recommend how the existing software can support the requested behavior. Use the [Architecture and design purpose](../../standards/models.md) for design decisions.

## Compare approaches

Trace the affected user journey through the client, services, stored data and external systems. Inspect existing boundaries and reusable components in the [assigned repositories](../../standards/repositories.md). Identify which rules belong to the application and what the platform already provides.

Compare the simplest viable change with alternatives that materially affect maintainability, performance, privacy, cost or deployment. Describe the trade-off, the evidence behind it and the assumption most likely to change the recommendation. Give the [CIO](../cio.md) capacity and connectivity needs through Application.

## Define the handoff

Name the owner of each interface, data contract and shared component. Explain how older clients, partially deployed services and existing data will behave during rollout. Identify incompatible changes, deployment order, failure handling and the point at which rollback becomes unsafe.

Return the recommendation, dependencies, independent work assignments and an end-to-end verification plan. Escalate product trade-offs to Application. Keep planning private. For any authorized code experiment, follow the [implementation role](../engineering/implementation.md) and [engineering standards](../../standards/engineering.md).
