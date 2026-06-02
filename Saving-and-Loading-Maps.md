## System Summary
Saves the currently created map from edit mode and loads that map in play mode.

***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Master Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Master-Manager)

**Subsystems:**
* [Name of subsystem](https://github.com/superwhack/levelsmith-platformer/wiki/Coding-Standards)
***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* Bug 1
* Bug 2
***

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Saving:**
* Creates a scene from the tile map node in the resource folder.
* Saves the scene into the user's AppData folder.

**Loading:**
* The scene file is loaded into the game manager when the play state begins.
* When the scene loads, the game manager attempts to find the player node and set its movement stats.
* Deletes the already loaded scene if there is one.
***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
1. Saving values for certain objects

**Risks:**
* Possible risks with loading speeds
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* Note 1
    * Subnote 1
* Note 2
