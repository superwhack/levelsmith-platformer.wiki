## System Summary
The player control is what enables the player to move and interact with the level they've built in the testing mode.

The player controller is what handles player input in the testing mode as well as how the player interacts with the environment existing in the level, it is what handles the logic when certain tile types are hit and all of the different values that can be modified in the editor pertaining to the player (speed, jump height, etc). There are also four different movement presets available for the player, allowing users to easily set their movement type.

***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Game Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Game-Manager)
* [Camera Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Camera-Manager)

***

## Related Controls
_List of related controls._

**Key(s):**
* **Space:** Jump if on ground, or if there's enough Coyote Time left
* **A:** Move Left
* **D:** Move Right
* **S:** Drop down through One-Way tiles
* **P:** Pause / Unpause game
***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* None Currently
***

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Player Controlling:**
* Player can jump and move around the environment
* Friction and air control alter how quickly the player can accelerate or decelerate

**Player Interaction:**
* Player touches different tile types to interact with them
* Depending on the type, the player encounters a different effect
* All tiles except death tiles can only be interacted with by landing on top of them
* When falling or walking out of bounds, the player is force killed.

**Modifiable Values:**
* Different stats (movement speed, fall speed, jump height, FPS, coyote time, and air control) are all present
* Modifying the values changes how the player moves around in the level
* Four different presets for easily setting between movement presets for the player.

***

## Important Variables
_Name the most important variables, their type, and what their purpose is_

* **`groundSpeed : float`** = The speed of the player when on the ground.

* **`jumpheight : float`** = The amount of tiles the player can jump.

* **`airControl : float`** = The amount of control the player has midair. 

* **`fallSpeed : float`** = How quickly the player falls in air.

* **`coyoteTime : float`** = How long after stepping off a platform the player can still jump.

* **`playerMovementPreset : PlayerMovementPreset`** = The currently selected and applied player movement preset.


## Important Functions
_Name of the most important functions, their parameters, and what they do._

* **`func run() -> void`**: Handles left and right movement for the player, including deceleration when there is no input. The airControl variable also effects the movement speed of the player in air within this function.

* **`func jump() -> void`**: Handles the jumping of the player based on the jumpHeight.

* **`func take_damage(amount: int) -> void`**: Deals *amount* damage to the player based on their health, and if their health is <= 0, executes die().

* **`func detect_tiles() -> void`**: Detect the object the player is touching, including enemies or tiles, and apply the correct effects based on that collision.

***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
1. Using FPS to make animations
2. Changing hitbox to a rectangle.

**Risks:**
* Due to how collision detection currently works, the hitbox for the player is still a circle and not a rectangle, currently I am not aware of a fix for collision detection so it doesn't mess up when dealing with a flat hitbox.
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* None
