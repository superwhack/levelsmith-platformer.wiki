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
* **Loading Screen Transitions**: Displays a screen wipe animation before expensive state transitions begin and hides it only after the destination state has finished initializing.
* **Saving and Loading Tilemaps**: Saves and loads tilemaps from their resource in the user folder.
* **Creating a Border**: Creates a border around the buildable grid.
* **Screen Transitions**: Shows a loading screen with a dithered fade transition whenever switching between screens.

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
* **`loadingScreen: CanvasLayer`** = An exported reference to the loading screen overlay used during state transitions.
* **`loadingAnimation: AnimationPlayer`** = An exported reference to the AnimationPlayer that controls the screen wipe animations.
* **`mainMenuControl: Control`** = An exported reference to the main menu control node.
* **`loadingTweenTime: float`** = A value describing how long the loading screen appears/disappears
* **`loadingHold: float`** = A value describing how long the loading screen holds before disappearing.

## Important Functions
_Name of the most important functions, their parameters, and what they do._

* **`func screen_wipe_in() -> void`**: Plays the screen wipe animation that covers the screen before expensive loading or initialization begins.

* **`func screen_wipe_out() -> void`**: Plays the screen wipe animation that reveals the destination state after loading has completed.

* **`func level_setup(levelName: String, newSize: Vector2i) -> void`**: Creates a new level by initializing the world size, camera, level data, and entering the edit state.

* **`func create_bedrock_border() -> void`**: Creates a border of unbreakable tiles around the buildable grid.

* **`func import_level_and_edit() -> void`**: Imports the selected level into the editor, restores saved properties, and transitions into the edit state.

* **`func edit() -> void`**: Transitions the project into the editor state, restoring editor UI, tools, and enemy positions.

* **`func play() -> void`**: Transitions the project into the play state, saves the current level, initializes gameplay, and loads the playable tilemap.

* **`func main_menu() -> void`**: Transitions the project into the main menu state, hides gameplay/editor systems, and refreshes the level list.

* **`func save_tilemap() -> void`**: Saves the editor tilemap as a PackedScene in the user folder.

* **`func load_tilemap() -> void`**: Loads the saved tilemap from the user folder into the Game Manager.

***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
None

**Risks:**
* None
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* The dithering transparency shader was generated by Claude.
