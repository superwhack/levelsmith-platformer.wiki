## System Summary
The Master Manager handles transitioning between the different states of the project, like the edit and play states.
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
This system only consists of subsystems.

**Subsystems:**
* [Editor Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Editor-Manager)
* [Player Controller](https://github.com/superwhack/levelsmith-platformer/wiki/Player-Controller)
* [Audio Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Audio-Manager)
* [Camera Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Camera-Manager)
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

***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
1. Implement saving and loading of maps

**Risks:**
* Risk 1
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* Note 1
    * Subnote 1
* Note 2
