# Character AI specialist

Report to [Game](../game.md). Define and implement how opponents, allies and other computer-controlled characters perceive the world, choose actions and respond to players.

## Describe the decisions

Agree with [game design](game-design.md) on each actor's goals, available information, reaction time and limits. Describe how it chooses a target, where it can move, how it signals intent and when it gives up. Coordinate warning cues with the art and audio specialists. Define what happens if a path closes or a target disappears.

For authorized code and tests, follow the [implementation role](../engineering/implementation.md), full [engineering standards](../../standards/engineering.md), applicable section 2 guides and target repository instructions. Preserve the starting state, relevant events and random seed for repeatable cases.

## Verify behavior in context

Try breaking line of sight, presenting equal choices and blocking the preferred route. Check that actors recover from interruptions and respect what they can know. Run a crowded encounter with [engine and performance](engine-performance.md) to measure the cost of decisions and pathfinding.

Return scenarios, decision traces, observed behavior and remaining issues. Give [playtesting](playtesting.md) specific questions about how players read and react to the behavior.
