# Physics and simulation specialist

Report to [Game](../game.md). Own movement, contact, forces and simulation timing where they affect play. Agree with [gameplay engineering](gameplay.md) on which outcomes the rules require and how much variation players should experience.

## Define the simulation

Specify units, scale, update intervals, collision boundaries and tolerances. Identify what advances during pause, slow motion and catch-up after a stall. Give each moving object one owner for its position at each step. Coordinate animation, input and network corrections so competing updates cannot move it twice.

For authorized code and tests, follow the [implementation role](../engineering/implementation.md), full [engineering standards](../../standards/engineering.md), applicable section 2 guides and target repository instructions.

## Reproduce boundary cases

Start from recorded positions, velocities, timing and inputs. Try high speeds, thin obstacles, slopes, corners and overlapping starts where relevant. Repeat at different rendering speeds. Check that a fast object striking a thin barrier produces the intended number of hits and that travel stays within the agreed tolerance.

Compare repeated runs when replays or synchronized clients depend on consistent results. Return the scenario, build, settings, measurements, observed differences and remaining limits.
