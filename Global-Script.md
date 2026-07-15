## System Summary
_Descriptive summary of what the system is and what it does._

A script containing enums and signals used across all other scripts.
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Master Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Master-Manager)

## Related Controls
_List of related controls._

**N/A**

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* None

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Global Enums:**
* `State`: The state of the application.
* `Tool`: The tools used during the editor state.
* `HotbarState`: The state of the object hotbar in the editor state.
* `BoxBrushState`: The state of the box brush, to determine wait times for confirmation.
* `TileType`: The different tiles and their numeric indices. (MUST MATCH `TileSet.tres`)
* `EntityType`: The numeric indices of the entities and props.

**Global Signals:**
* `death`: Emitted when the player dies, resetting the scene.
* `reload`: Emitted when the level scene is reloaded.
* `complete`: Emitted when the player reaches the goal, returning to editor state.
* `levelCreated`: Emitted when a new level is created from the main menu.
* `checkpointCollected`: Emitted whenever the player reaches a checkpoint.

***

## Important Variables
_Name the most important variables, their type, and what their purpose is_

* **`BEDROCK_CORNER: int = 9997`** = The first index of the border tile that surrounds every level. Used as the margin in several other scripts to prevent placing.
* **`BEDROCK_WALL: int = 9998`** = The second index of the border tile that surrounds every level.
* **`ERASING_TILE: int = 9999`** = The index of the erasing tile graphic. Used purely for previews.
* **`TILE_SIZE: int = 128`** = The size of all cells in pixels.


## Important Functions
_Name of the most important functions, their parameters, and what they do._

* N/A

***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
N/A

**Risks:**
* N/A
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* `TILE_SIZE` should have its name edited for consistency: "CELL_SIZE"