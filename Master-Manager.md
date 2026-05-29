## System Summary
The Master Manager handles transitioning between the different states of the project, like the edit and play states.
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Level Editor](https://github.com/superwhack/levelsmith-platformer/wiki/Level-Editor-State)

**Subsystems:**
* [Name of subsystem](https://github.com/superwhack/levelsmith-platformer/wiki/Coding-Standards)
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
* Bug 2
***

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Feature Name:**
* Description of feature (break into bullet points)
* Contains the world size of the level as a Vector2i.

***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
1. Implement tiles placed in editor carrying over to play mode
2. Implement saving and loading of maps

**Risks:**
* Risk 1
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* Note 1
    * Subnote 1
* Note 2
