## System Summary
The Grid Lines is a simple TileMapLayer that holds the grid lines in each cell, and gets auto-populated once a level is created or loaded. 
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Editor Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Editor-Manager)
***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* None.
***

## Feature List / Breakdown of Features

* **Grid Lines**: The TileMapLayer where grid line tiles are placed into. This allows the user to see all of the grid.
* **Mipmaps**: Allow the grid lines to be viewable from further zooms.

***

## Important Variables
_Name the most important variables, their type, and what their purpose is_

* **`masterManager: Node2D`** = An exported reference to the master manager.
* **`gridSize: Vector2i`** = The level width and height, stored in a Vector2i to be as accurate as possible.


## Important Functions
_Name of the most important functions, their parameters, and what they do._

* **`func fill_grid_lines() -> void`**: Fills in the grid lines tile map with grid lines.

***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
1. None.

**Risks:**
* The only current risk might be the way that the GridLines.gd retrieves the MasterManager.tscn, as it needs to grab the MasterManager while in the MasterManager scene.
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* None.
