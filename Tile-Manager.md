## System Summary
The Tile Manager handles the placing and deleting of tiles, whether by the Brush or Box Brush tools.
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Editor Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Editor-Manager)
* [Tool Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Tool-Manager)
* [Tiles & Entities](https://github.com/superwhack/levelsmith-platformer/wiki/Tiles-&-Entities)

***

## Related Controls
_List of related controls._

Controls are as listed in the Tool Manager, as this manager simply handles the actual functions after the key presses.

***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* No Bugs
***

## Feature List / Breakdown of Features

* **Tools**: Different tools have different functionality, and each behave in their own way as handled by this manager.
  * **Brush**: The Brush tool can be clicked or dragged onto the grid space to create or delete tiles. This tool cannot delete entities, nor edit their properties.
  * **Box Brush**: The Box Brush tool can be dragged on the grid space to fill or delete a specified area. This tool will skip over entities, refusing to fill or delete them.

***

## Important Variables
_Name the most important variables, their type, and what their purpose is_

* **`editorManager: Node2D`** = An exported reference to the editor manager.
* **`toolManager: Node2D`** = An exported reference to the tool manager.
* **`tileMap: TileMapLayer`** = An exported reference to the main tile map.
* **`previewTile: TileMapLayer`** = An exported reference to the preview tile map.

* **`brushObject: int`** = An onready variable for the ID of the object being placed. Pulled from Tool Manager.

## Important Functions
_Name of the most important functions, their parameters, and what they do._

* **`func place_tile(clickPosition : Vector2) -> void`**: Places down the selected brush tile on the position that the user clicks, using _clickPosition_.

* **`func delete_tile(clickPosition : Vector2) -> void`**: Deletes the tile on the position that the user clicks, using _clickPosition_.

* **`func box_place(firstCorner: Vector2, secondCorner: Vector2) -> void`**: Places all of the tiles within a given _firstCorner_ and _secondCorner_.

* **`func box_delete(firstCorner: Vector2, secondCorner: Vector2) -> void`**: Deletes all the tiles within a given _firstCorner_ and _secondCorner_.


***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
* None


**Risks:**
* None as of right now.
***