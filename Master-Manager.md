## System Summary
The Master Manager handles transitioning between the different states of the project, like the edit and play states.
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
This system only consists of subsystems.

**Subsystems:**
* [Editor Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Editor-Manager)
* [Game Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Game-Manager)
* [Audio Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Audio-Manager)
* [Camera Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Camera-Manager)
* [Main Menu Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Main-Menu)
* [Import/Export Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Importing-and-Exporting)
***

## Related Controls
_List of related controls._

**Key(s):**
* **Play Button:** Shows the play scene when clicked
* **Pause Button:** Shows the edit scene when clicked
* **Reset Button:** Resets the play scene when clicked
***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* The transition to the play scene does not fully close the edit scene, so tiles from there are invisible but can be interacted with. This will likely be fixed when carrying over tiles is implemented.
***

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Feature Name:**
* **State Switch**: Switches the state from editing/playing. This sets all flags and scenes as the user may expect when switching.
* **Saving and Loading Tilemaps**: Saves and loads tilemaps from their resource in the user folder.
* **Creating a Border**: Creates a border around the buildable grid.

***

## Important Variables
_Name the most important variables, their type, and what their purpose is_

* **`editorManager: Node2D`** = An exported reference to the editor manager.
* **`toolManager : Node2D`** = An exported reference to the tool manager.
* **`gameManager: Node2D`** = An exported reference to the game manager.
* **`entityManager: Node2D`** = An exported reference to the entity manager.
* **`audioManager: Node`** = An exported reference to the audio manager.
* **`cameraManager: Camera2D`** = An exported reference to the camera manager.
* **`editorManagerCanvas: CanvasLayer`** = An exported reference to the UI for the editor manager.
* **`gameManagerCanvas: CanvasLayer`** = An exported reference to the UI for the game manager.
* **`mainMenuControl: Control`** = An exported reference to the main menu control node.

## Important Functions
_Name of the most important functions, their parameters, and what they do._

* **`func level_complete() -> void`**: Puts the user back into the edit scene, and sets the level as validated.

* **`func level_setup( levelName: String, newSize: Vector2i ) -> void`**: creates new level -> grid size area, name, create gridlines, adjust camera bounds, enter edit state ( calls edit() ).

* **`func create_bedrock_border() -> void`**: Creates a border of unbreakable tiles around the grid.

* **`func import_level_and_edit() -> void`**: Imports the level data stored in the Import/Export Manager into the editor state's tile map, then switches to the edit state.

* **`func main_menu() -> void`**: Hides non-main menu elements an displays the main menu to the user.

* **`func edit() -> void`**: Puts the user into the edit state. Sets the states of many nodes and components as appropriate for the edit state. 

* **`func play() -> void`**: Puts the user into the play state. Sets the states of many nodes and components as appropriate for the play state. 

* **`func main_menu() -> void`**: Puts the user into the menu state. Sets the states of many nodes and components as appropriate for the menu state. 

* **`func save_tilemap() -> void`**: Saves the tile map as a scene file into the user folder. 

* **`func load_tilemap() -> void`**: Loads the tile map located in the user folder. 

***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
1. Implement saving and loading of maps

**Risks:**
* None
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* None
