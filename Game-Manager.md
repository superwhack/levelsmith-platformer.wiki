## System Summary
The Game Manager handles much of the functionality related to the Play State. This includes making sure the player is spawned correctly on start, applying settings and presets, pausing the play scene, and resetting the scene.

This manager also consists of the edit button, the reset button, and every object that has been placed in the edit scene, including the player controller.

***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Master Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Master-Manager)

**Subsystem(s):**
* [Player Controller](https://github.com/superwhack/levelsmith-platformer/wiki/Player-Controller)
* should prolly add enemies here as well

***

## Related Controls
_List of related controls._

Any controls would be related to the player, which are under the [Player Controller](https://github.com/superwhack/levelsmith-platformer/wiki/Player-Controller) wiki page.
***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* None Currently
***

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Edit Button**: Brings the user back to the edit state and scene, setting everything back as it was.
**Reset Button**: Resets the scene, putting the player, enemies, and anything else back to where it was.
**Player**: The player itself, which the user can control. The movement properties are also applied during this state.
**Enemies**: Enemies exist in this state and scene, and begin to execute their functionality on ready.

***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
1. Using FPS to make animations
2. Adding a true pause


**Risks:**
* No risks at the moment.
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* No
    * Notes
