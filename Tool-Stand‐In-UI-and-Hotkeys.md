## System Summary
A basic toolbar for changing the user's current tool and selecting from a grouping of tiles, along with available hotkeys, allowing for quick swapping of tools and tiles.
***

## Connected Systems

**Parent System:**
* [Level Editor State](https://github.com/superwhack/levelsmith-platformer/wiki/Level-Editor-State)
***

## Related Controls
_List of related controls._

**Key(s):**
* Z: Swaps the current tool to the Brush tool.

* X: Swaps the current tool to the Box Brush tool.

* C: Swaps the current tool to the Cursor tool.

* 1-6: Swaps between tiles.

***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* No current bugs known.
***

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Tool Stand-in UI and Hotkeys:**
* Stand-in UI buttons for changing the current tool and tiles
* Hotkeys for quickly swapping the current tools and tiles

***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
1. Implementing a full toolbar
2. Creating inputs in the input map and replacing lines in EditorManager.gd
3. Adding better visuals around the buttons for tools and tiles

**Risks:**
* A new script had to be created under the ToolSwitch scene, which holds all the new UI elements. All this new script does is use signals to execute the correct function with EditorManager.gd, but it was not originally a part of the UML.
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* Note 1
    * Subnote 1
* Note 2
