## System Summary
_Descriptive summary of what the system is and what it does._

Preview lines are UI elements in the editor state that show the movement path of a flying enemy or a moving platform.
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Editor Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Editor-Manager)
* [Property Menu](https://github.com/superwhack/levelsmith-platformer/wiki/Property-Editing)

**Parent Systems:**
* [Flying Enemy](https://github.com/superwhack/levelsmith-platformer/wiki/Flying-Enemy)
* [Moving Platform](https://github.com/superwhack/levelsmith-platformer/wiki/Moving-Platform)
***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* Preview line may disappear when zooming out too far
***

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Preview Line:**
* Displays the plane where a flying enemy or moving platform will move.
* Updates when the offset for its parent entity is changed via the property menu
***

## Important Variables
_Name the most important variables, their type, and what their purpose is_


* **`startpoint : Sprite2D`** = A sprite that originates at the center of the tile of its parent entity.
* **`endpoint : Sprite2D`** = A sprite that rotates according to where the preview line points.
* **`parent : Node2D`** = A reference to the parent entity. 

## Important Functions
_Name of the most important functions, their parameters, and what they do._

* **`func update(offset : Vector2) -> void`**: Updates the line's position and points direction. 

***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
1. N/A

**Risks:**
* N/A
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* N/A