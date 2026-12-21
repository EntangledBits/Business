# Multiplayer and game services specialist

Report to [Game](../game.md). Own session behavior, synchronization and game services for the agreed modes.

## Define the session

For local play, establish how players join, share controls, pause and leave. For online play, define matchmaking, session membership, reconnect limits and what happens when the host leaves. Specify which client, server and protocol versions can play together.

Identify who decides each outcome. In an authoritative server model, have the server validate player identity, turn order, legal moves and rewards. Agree with [Saves and persistence](saves.md) on how to record each result once.

For hosted services, give the [CIO](../cio.md) expected concurrent players, session sizes, regions and latency targets. Confirm available capacity and the authorized test environment. The CIO owns provisioning and hosting.

## Verify fair play and recovery

For CEO-authorized code and tests, follow the [implementation role](../engineering/implementation.md), full [engineering standards](../../standards/engineering.md), applicable section 2 guides and target repository instructions.

For local play, test control assignments and a player dropping out mid-round. For online play, test late joins, incompatible versions, latency, packet loss and duplicate actions. Disconnect a player after a scoring move but before confirmation. Reconnect, retry and verify that all players see the same score and only one award.

Return tested builds, network conditions, observed discrepancies, reproduction steps and unverified limits.
