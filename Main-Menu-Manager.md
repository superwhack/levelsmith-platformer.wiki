## System Summary
The Main Menu Manager handles all buttons, functions, and data relating to the main menu. The project will start with play and edit Node2Ds hidden, and the main menu Control node shown.
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Master Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Master-Manager)

**Subsystems:**
* [Tool Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Tool-Manager)
  * [Tile Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Tile-Manager)
  * [Entity Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Entity-Manager)
* [Grid Lines](https://github.com/superwhack/levelsmith-platformer/wiki/Grid-Lines)
* [Preview Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Preview-Manager)
* [Custom Cursor Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Custom-Cursor-Manager)
* [Hotkey Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Hotkey-Manager)


***

## Related Controls
_List of related controls._

While the Editor Manager does not have any controls itself, controls related to tools and modifying the grid are under Tool Manager, whereas hotkeys for switching tools are under Hokey Manager.
***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_



- When holding left click on any button in main menu, the held down visual state is present until you release even when that buttons popup has appeared.
- File Dialog input not getting read, cannot close or open files

***

## Feature List / Breakdown of Features
- New Level Button: shows the new level pop-up
    - Create Button: as of now directly calls .edit() on menu manager, bringing the global state to EDIT
    - Cancel Button: hides the new level pop-up

- Import Level Button: shows the import level pop-up
    - Create Button: as of now shows the invalid file-path message since loading files is not implemented
    - Cancel Button: hides the import level pop-up
    - Browse Button: opens file dialog, doesn't have functionality at the moment

- Quit Button: exits the application

## Important Variables
_Name the most important variables, their type, and what their purpose is_

**masterManager: Node2D** = A reference to Master Manager.


**buttonNewLevel: Button** = A reference to New Level button in Main Menu Control Node.

**buttonImportLevel: Button** = A reference to Import Level button in Main Menu Control Node.

**buttonLoadExample: Button** = A reference to Load Example button in Main Menu Control Node.

**buttonQuit: Button** = A reference to Quit button in Main Menu Control Node.


**overlayNewLevel: ColorRect** = A reference to New Level ColorRect in Main Menu Control Node.

**overlayImportLevel: ColorRect** = A reference to Import Level ColorRect in Main Menu Control Node.


**buttonNewLevelCreate: Button** = A reference to New Level button child: create button.

**buttonNewLevelCancel: Button** = A reference to New Level button child: cancel button.

**fieldNewLevelName: LineEdit** = A reference to New Level button child: level name field.

**fieldNewLevelX: LineEdit** = A reference to New Level button child: grid size X field.

**fieldNewLevelY: LineEdit** = A reference to New Level button child: grid size Y field.


**buttonImportLevelCancel: Button** = A reference to Import Level button child: cancel button.

**buttonImportLevelOpen: Button** = A reference to Import Level button child: open button.

**buttonImportLevelBrowse: TextureButton** = A reference to Import Level button child: browse button.

**fieldImportLevelPath: LineEdit** = A reference to Import Level button child: filepath field.

**panelInvalidPath: PanelContainer** = A reference to Import Level button child: invalid path panel.


**fileExplorer: FileDialog** = A File Dialog for opening file explorer

## Important Functions
_Name of the most important functions, their parameters, and what they do._

**func change_current_hotbar(newState: Global.HotbarState) -> void**: Changes the object hotbar.

**func get_grid_mouse_position(mousePosition: Vector2) -> Vector2**: Returns a Vector2 of the current cell the mouse is in.

**func check_out_of_bounds(mousePosition: Vector2i) -> bool**: Returns whether the mouse is considered out of bounds of the grid.

**func open_asset_manager() -> void**: Opens up the asset manager, and pauses the editing scene. 


***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**

- New Level Overlay
     - store values of name, x, and y fields to be used in a future function for creating a new level
     - create some sort of pop-up or custom behavior for pressing create without the fields filled out

- Import Level Overlay
     - Fix file dialogue input issues
     - allow for properly loading a custom level file

- Level List
     - All implementation of this needs to get done


**Risks:**


- script bloated by references


***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._


- none.
