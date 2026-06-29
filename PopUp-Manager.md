## System Summary
_Descriptive summary of what the system is and what it does._

The PopUp Manager handles the creation and display of custom popup templates in the editor. It is primarily used for displaying error messages to the user, but it can also be used to display other types of messages as well (Templates and code would need to be created for more popUp types). 
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* No connected systems

**Subsystems:**
* No subsystems
***

## Related Controls
_List of related controls._

**Key(s): (key)**
* No controls
***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* No bugs
***

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Error Popup:**
* Popup message for errors that can be called anywhere in the script at long as a reference to PopUpManager exists
* Greys out project behind popup and prevents interaction until resolved
* Default generic message if no parameters filled out during creation
* Popup scales with content inside

***

## Important Variables
_Name the most important variables, their type, and what their purpose is_

* **`ERROR_TEMPLATE: PackedScene`** = A preloaded and constant template for the popup message. 

## Important Functions
_Name of the most important functions, their parameters, and what they do._

* **`func create_error_popup(title: String, body: String) -> void`**: Creates an new popup with the given _title_ and _body_ for the message.

* **`func create_multi_error_popup(title: String, body: Array[String]) -> void`**: Creates an new popup with the given _title_ and a series of errors in _body_ for the message.
***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
1. Create new popup templates for other message types (if needed).
2. Apply styling to the popup that fits the rest of the UI.

**Risks:**
* No risks
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* Code exists for a popup stack, but is currently commented out.