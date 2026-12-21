# Gameplay engineering specialist

Report to [Game](../game.md). Implement player actions, game rules and the transitions between states. Work from the examples agreed with [game design](game-design.md).

## Establish who controls the outcome

For each action, identify the starting state, valid input, rule that decides the result and visible feedback. Agree with [multiplayer](multiplayer.md) on where shared decisions are made and with [saves](saves.md) on which changes persist. Keep one owner for each effect so a repeated animation or delayed message cannot grant a reward twice.

For authorized code and tests, follow the [implementation role](../engineering/implementation.md), full [engineering standards](../../standards/engineering.md), applicable section 2 guides and target repository instructions. Write tests first for valid, rejected, repeated and interrupted actions. Control time and chance where necessary to reproduce outcomes.

## Check the playable result

Exercise the change in the running game. For example, interrupt a charged action by pausing, taking damage or leaving the scene. Check whether the action completes, which resources it consumes and whether the animation, sound and display agree with the final state.

Return the revision, test results, play steps, observed differences and unresolved rules to Game.
