## System Summary
_Descriptive summary of what the system is and what it does._

The Stationary Enemy is immobile and has no behavior.
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Enemies](https://github.com/superwhack/levelsmith-platformer/wiki/Enemies)
* [Entity Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Entity-Manager)

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* None

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Behavior:**
* Sits idle while facing the chosen direction.
* Damages the player on contact.
* Can be killed by jumping on top of it.

***

## Important Variables
_Name the most important variables, their type, and what their purpose is_

* **`isFacingRight : bool`** = Toggle for whether the stationary enemy faces right or left.
* **`gravityEnabled : bool`** = Toggle for whether the stationary enemy has gravity applied to it.

## Important Functions
_Name of the most important functions, their parameters, and what they do._

* **`func update_flipped(facingRight : bool = isFacingRight) -> void`**: Ensures the sprite faces left or right depending on either `isFacingRight` or an optional parameter.

***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
1. Add default animations for idle and death
2. Add Asset Manager compatibility

**Risks:**
* N/A
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* N/A
