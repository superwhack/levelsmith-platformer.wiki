## System Summary
A script to handle key inputs corresponding to various actions.
***

## Connected Systems
_List of connecting/parent/subsystems._

**Parent System:**
* [Editor Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Editor-Manager)

**Connecting System(s):**
* [Tool Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Tool-Manager)
* [Tile Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Tile-Manager)
* [Entity Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Entity-Manager)


***

## Related Controls
_List of related controls._

**General:**
* R: Rotate object being placed
* Z: Use brush tool
* X: Use box brush tool
* C: Use cursor tool
* F: Toggle Foreground/Background props
* Ctrl-S: Export current level.
* Enter: Goes into play mode.

**Tile Keys:**
* 1: Solid
* 2: Slope
* 3: One-Way
* 4: Bounce
* 5: Ice
* 6: Slime
* 7: Hazard
* 8: Death

**Entity Keys:**
* 1: Player
* 2: Coin
* 3: Patrolling Enemy
* 4: Stationary Enemy
* 5: Shooting Enemy
* 6: Flying Enemy 
* 7: Moving Platform
* 8: Goal
* 9: Checkpoint

**Prop Keys:**
* 1-6: Props 1 to 6
***

## Bugs

* None
***

## Feature List / Breakdown of Features

* **Hotkeys**: Hotkeys exist for each tile, entity, prop, and tool for easy switching.
***

## Important Variables
_Name the most important variables, their type, and what their purpose is_

* **`editorManager: Node2D`** = An exported reference to the editor manager.
* **`toolManager: Node2D`** = An exported reference to the tool manager.
* **`entityManager: Node2D`** = An exported reference to the entity manager.

## Important Functions
_Name of the most important functions, their parameters, and what they do._

* **`func _unhandled_key_input(event: InputEvent) -> void`**: Takes in the _input_ from the user to determine what hotkey they are currently using based on other states.

***

## Future Work / Risks

**Future Work:**
1. More hotkeys may need to be added, especially when doing a more polish and quality of life focused passthrough. 

**Risks:**
* None
***

## Miscellaneous Notes
* None