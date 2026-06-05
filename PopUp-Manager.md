## System Summary
_Descriptive summary of what the system is and what it does._

The PopUp Manager handles the creation and display of custom popup templates in the editor. It is primarily used for displaying error messages to the user, but it can also be used to display other types of messages as well (Templates and code would need to be created for more popUp types). 
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Name of connected system](https://github.com/superwhack/levelsmith-platformer/wiki/Coding-Standards)

**Subsystems:**
* [Name of subsystem](https://github.com/superwhack/levelsmith-platformer/wiki/Coding-Standards)
***

## Related Controls
_List of related controls._

**Key(s): (key)**
* Description of control
***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* Bug 1
* Bug 2
***

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Error Popup:**
* Popup message for errors that can be called anywhere in the script at long as a reference to PopUpManager exists
* Greys out project behind popup and prevents interaction until resolved
* Default generic message if no parameters filled out during creation
* Popup scales with content inside

***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
1. Create new popup templates for other message types (if needed).

**Risks:**
* Risk 1
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* Code exists for a popup stack, but is currently commented out.