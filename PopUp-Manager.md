## System Summary

The PopUp Manager handles the creation and display of custom popup templates in the editor. It is primarily used for displaying error messages to the user, but it can also be used to display other types of messages as well (Templates and code would need to be created for more popUp types). 
***

## Connected Systems

**Connecting Systems:**
* No connected systems

**Subsystems:**
* No subsystems
***

## Related Controls

**Key(s): (key)**
* No controls
***

## Bugs

* No bugs
***

## Feature List / Breakdown of Features

**Error Popup:**
* Popup message for errors that can be called anywhere in the script at long as a reference to PopUpManager exists
* Greys out project behind popup and prevents interaction until resolved
* Default generic message if no parameters filled out during creation
* Popup scales with content inside

***

## Important Variables

* **`ERROR_TEMPLATE: PackedScene`** = A preloaded and constant template for the popup message. 

## Important Functions

* **`func create_error_popup(title: String, body: String) -> void`**: Creates an new popup with the given _title_ and _body_ for the message.

* **`func create_multi_error_popup(title: String, body: Array[String]) -> void`**: Creates an new popup with the given _title_ and a series of errors in _body_ for the message.
***

## Future Work / Risks

**Future Work:**
1. None

**Risks:**
* No risks
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* Code exists for a popup stack, but is currently commented out.