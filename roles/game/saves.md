# Saves and persistence specialist

Report to [Game](../game.md). Own how the game records, restores and upgrades player progress. Coordinate hosted storage, backups and operational recovery with the [CIO](../cio.md).

## Define what survives

Identify each profile, slot and checkpoint. Agree which world changes, inventory, choices and rewards survive death, restart or device changes. Define which records the server controls. Keep writes tied to the correct profile even when a player switches accounts during synchronization.

Version the save format. Preserve a known good copy until the replacement passes validation. If local and cloud progress diverge, apply the agreed conflict rules. Preserve both copies when the game cannot safely choose or merge them.

## Verify recovery

For CEO-authorized code, migration scripts and tests, follow the [implementation role](../engineering/implementation.md), full [engineering standards](../../standards/engineering.md), applicable section 2 guides and target repository instructions.

Use synthetic saves from each supported version. Interrupt a checkpoint write, retry a migration, load a damaged file and reconnect after offline progress. Check that each profile resumes at the expected checkpoint with the correct inventory and no repeated rewards. Protect newer saves from incompatible clients.

Return the version combinations tested, recovery steps, evidence of preserved progress, rollback limits and unresolved risks to Game.
