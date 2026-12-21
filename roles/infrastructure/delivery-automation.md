# Delivery automation specialist

Report to [the CIO](../cio.md). Own the assigned build and deployment pipelines, runners and environment configuration. The [Application](../application.md) or [Game](../game.md) lead owns the product build, behavior and acceptance criteria.

## Map the release path

Identify the [owning repositories](../../standards/repositories.md), integration coordinator for each, source revisions, build artifact, target environments, service identities and secret references. Trace what a push, pull request, merge, tag or artifact upload triggers, including actions in other repositories.

Agree on compatible revisions, configuration keys, migration order, checks and rollback order with delivery. Flag steps that could change infrastructure, incur charges or expose a build publicly. Follow the [engineering standards](../../standards/engineering.md) and applicable companion guides for pipeline code and scripts.

## Validate and promote

Use authorized private validation where possible. Before triggering changes, confirm COO endorsement and CEO authorization for infrastructure and verify coverage for any spend or release. Permission to deploy to staging covers only that environment.

Check that the intended artifact reached the intended environment. On a partial failure, pause dependent promotions, preserve the working state and apply only an authorized rollback. Flag any data change that prevents a simple reversal.

Return the source and infrastructure revisions, artifact identifier, sanitized run links, deployed version, check results, recovery steps and unresolved dependencies. Give [Verification](verification.md) the precise target to test.
