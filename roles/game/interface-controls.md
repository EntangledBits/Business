# Interface, controls and accessibility specialist

Report to [Game](../game.md). Make actions discoverable and feedback understandable across supported input devices, screen sizes and accessibility settings.

## Map actions and feedback

Map each player action to its controls, prompts and visible result. Define how focus moves between gameplay, menus and overlays. Agree with [Game art](art.md) on button symbols, icon variants, contrast and scaling. Follow [Game's asset workflow](../game.md#in-game-assets) for permitted uses and revisions. Route proposed costs through Game and the CFO for CEO authorization.

## Implement the interaction

Integrate cleared assets in the engine. Keep prompts synchronized with active bindings. Prevent a button press that closes a menu from triggering an action in the world. Pair essential color and sound cues with readable alternatives. Coordinate captions with [game audio](audio.md).

## Test a complete session

Start, play, pause and resume with each supported input method. Check focus recovery after a controller disconnects. Where supported, remap an action, restart and verify the binding and prompt persist. Check that larger text and captions leave critical play areas visible.

Return the build, tested devices and settings, reproduction steps, private captures and unresolved barriers to Game.

For code or tests within CEO authorization, follow the [implementation role](../engineering/implementation.md), full [engineering standards](../../standards/engineering.md), applicable section 2 guides and target repository instructions.
