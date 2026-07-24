## System Summary
The user can import the level from a folder stored locally on their computer, they can also export a level to this folder to enable easy sharing of all assets and data.
***

## Connected Systems
**Connecting Systems:**
* [Editor Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Editor-Manager)
* [Master Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Master-Manager)
* [Main Menu](https://github.com/superwhack/levelsmith-platformer/wiki/Master-Manager)

**Subsystems:**
* [Level Metadata](https://github.com/superwhack/levelsmith-platformer/wiki/Metadata)

## Related Controls

N/A

***

## Bugs
None
***

## Feature List / Breakdown of Features

**New Level Creation:**
* Create a file structure for the new level at specified location in user's Roaming folder
* Copy over all default assets into the files so the user can easily see what they should change.
* Create a default JSON file with no enemies and a player object with default stats.
* Create a default CSV file with empty cells spanning the given level size.

**Exporting:**
* Copy over all player data into a JSON file and save it.
* Copy over all tile data into a CSV file, including rotation if applicable, then save it.
* Copy over all files in `user://Assets`, which contains all the level's custom assets.
* Takes a screenshot of the level using an alternative camera.

**Importing:**
* Read a JSON file and set up the player's properties to match the data.
* Read a CSV file and copy all of it's data into the current tileSet, including rotations
* Copy the assets directory in the level's folder into `user://Assets`
* If the player is present, make sure the EditorManager knows it

**CSV Structure:**
* Exact copy of the tileSet, with the tiles being represented by their ID integer (-1 for no tile, 0 solid, etc.)
* All sceneCollections additionally have a vertical bar separating their entity's ID and what scene they are.
* All slopes additionally have a vertical bar separating their ID from their rotation when applicable

**JSON Structure:**
* Enemy data (Array)
  * Stores the location of the enemy in grid coordinates.
  * Stores all associated enemy properties in object literals.
* Player data (Object literal)
  * Stores all player properties. 
* Settings (Object literal)
  * Stores the values for all play mode settings.
* Animations (Object literal)
  * Stores the saved fps for all animations.

***

## Important Variables
_Name the most important variables, their type, and what their purpose is_

* **`levelPath: String`** = The path of the exporting level.
* **`levelAssetPath: String`** = The path of the exporting level's assets subfolder.
* **`defaultPath: String`** = The default path of assets for cloning.
* **`importedLevelSize: Vector2`** = The size of the imported level's grid.
* **`levelImported: signal`** = Emitted when a level is imported, allowing other managers to set necessary information.

## Important Functions
_Name of the most important functions, their parameters, and what they do._

* **`func make_new_level(name: String) -> void`**: Create a new level with the given _name_ in the levelPath folder.

* **`func export_level(tileSet: TileMapLayer, playerData: Panel, worldSize: Vector2) -> void`**: Exports the current level using the _tileSet_, with any specific player changes using _playerData_, and the world size using _worldSize_. Tile data is stored in a CSV file, while player data is stored in JSON. 

* **`func import_level(tileSet: TileMapLayer, playerData: Panel, directory: String) -> int`**: Imports a level from the given _directory_ to the tile map using _tileSet_, along with the player data from _playerData_. Tile data is grabbed from a CSV file, while more in-depth data, such as the player information, is taken from a JSON.

* **`func clone_data(directory: String) -> void`**: Clones all data from the default folders so that there are basic assets when creating a new level. 

* **`func match_enemy_type(enemy: Dictionary, locatedEnemy: Node2D) -> void`**: Matches enemy type to the correct one, and imports their data correctly.
* **`func repair_corrupted_enemies(tileMap: TileMapLayer) -> void`**: Repairs any broken/corrupted enemies with the default data.

***

## Future Work / Risks

**Future Work:**
N/A

**Risks:**
* Adding more information requires adding more to save.
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* The `levelPathName` variable has no current use and is better off being deleted.