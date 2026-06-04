## System Summary
The Custom Cursor Manager replaces the default mouse cursor with one that changes depending on states in the editor, as well as handling a selector frame on the tile the user's cursor hovers over.
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Editor Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Editor-Manager)
* [Tool Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Tool-Manager)

## Bugs

* None
***

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Custom Cursor:**
* Visually reflects the user's current tool (Brush, Box Brush and Cursor)
* Displays an X if the user is unable to place an object in the current cell.
* Reverts to the cursor image when hovering on UI elements.

**Selector Frame:**
* Snaps to the cell the user hovers on at any time.
* Changes appearance based on these states:
   * White: Default 
   * Red: When deleting tiles
   * Yellow: When hovering over an entity with the cursor tool (to edit)
   * Cyan: When moving entities
   * Invisible: When in a non-placeable area

***

## Future Work / Risks

**Future Work:**
1. Make the selector frame appear red when deleting entities and using box deletion.
2. Fix "cyan" state to enable when the hold timer reaches 0.

**Risks:**
* Image loading is based on the file path in the res directory. Moving files could cause reference problems if this script isn't updated accordingly.
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* Note 1
    * Subnote 1
* Note 2
