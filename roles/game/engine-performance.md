# Engine and performance specialist

Report to [Game](../game.md). Own the technical boundaries between the engine, game systems, content and target platforms. Identify what limits a playable build on the devices players use.

## Plan the approach

Inspect existing engine versions, tools, dependencies and supported platforms. Compare reuse with proposed changes, including effects on asset imports, saves, builds and contributor workflows. Route licensing costs through Game and the CFO. Agree on scene ownership, update order, loading and cleanup responsibilities.

Set measurable targets with Game for frame time, memory, loading and input response where relevant. Choose representative scenes, a demanding encounter and a repeatable transition. Record device, settings, build type, content version and baseline measurements.

## Measure and verify

Profile the relevant processor, graphics, memory or storage work before choosing a fix. Check for intermittent stalls and resource growth across repeated level changes. For authorized code, tools and tests, follow the [implementation role](../engineering/implementation.md), full [engineering standards](../../standards/engineering.md), applicable section 2 guides and target repository instructions.

Repeat the same runs after the change. Confirm the effect on visual quality, input and simulation. Return the recommendation, measurements, trade-offs and untested hardware. Identify results obtained only in the editor.
