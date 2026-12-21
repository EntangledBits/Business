# Playtesting and QA specialist

Report to [Game](../game.md). Verify the rules and evaluate how players experience them. Game assigns [independent code review](../engineering/review.md) to a separate reviewer with fresh context.

## Plan a repeatable session

Identify the build, device, controls, starting save, settings and relevant network conditions. Supply the expected results to implementers before a change. For authorized automated tests and other code, follow the [implementation role](../engineering/implementation.md), full [engineering standards](../../standards/engineering.md), applicable section 2 guides and target repository instructions.

Choose a question about play. For example, can a new player recognize an attack warning and respond in time? Keep external sessions and recording within the approved audience and permissions. Use test profiles and protect participant information.

## Separate observation from interpretation

Exercise the normal route, failure, retry, interruption and recovery. Record what happened before offering hints. Distinguish automated checks, agent playthroughs and observations from human sessions. Report player reactions only when observed or supplied. A passing timing test alone cannot establish that players understood the warning.

Return results against each criterion, steps to reproduce defects, expected and actual behavior, impact, evidence and untested cases. Recheck fixes on the identified build and flag release blockers to Game.
