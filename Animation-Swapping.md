## System Summary
_Descriptive summary of what the system is and what it does._

A script that handles all of the animation related aspects of the asset manager.
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Asset Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Asset-Manager)
***

## Related Controls
_List of related controls._

**Key(s): (Animation switch left and right arrows)**
* When clicked, the current animation switches to either the next or previous animation that the selected entity has.
**Key(s): (Frame switch left and right arrows)**
* When clicked, the current frame switches to either the next or previous frame that the selected animation has.
**Key(s): (Play/pause button)**
* When clicked, the current animation in the preview either plays or pauses.
**Key(s): (Stop button)**
* When clicked, the current animation stops and resets to the first frame.
**Key(s): (FPS SpinBox)**
* When the FPS value is changed, the animation playing will change how fast it plays to reflect that FPS.
***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* Bug 1
* Bug 2
***

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Animation loading:**
* Allows the user to open a file dialog and select a folder.
* All pngs within the folder will be copied over to the projects file system.

**Animation previewing:**
* Allows the user to see a loaded animation
* The user can change the FPS of the animation
* The user can manually switch through the frames
* The user can switch between the animations being previewed

***

## Important Variables
_Name the most important variables, their type, and what their purpose is_

* **`currentLoadedAnimation : Aray[Texture2D]`** = The animation that is currently being previewed, loaded into an array to quickly switch between the frames.
* **`entityAnimations: Array[String]`** = Multiple arrays of strings representing the names of each entity's animations for searching the file system.


## Important Functions
_Name of the most important functions, their parameters, and what they do._

* **`func get_animation_from_folder(folderName : String) -> Array[Image]`**: Gets and returns an array of all images within a given folder.
* **`func replace_animation(newAnimationPath : String) -> void`**: Replaces the currently selected animation with one chosen via the file dialog.
* **`func anim_change(next : bool) -> void`**: Changes to the next or previous animation.
* **`func frame_change(next : bool) -> void`**: Changes to the next or previous frame.
* **`func update_animation_preview() -> void`**: Updates the animation preview to accurately reflect the information being provided.
***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
1. Implement the new animations actually applying to the entities in the project.
2. Implement default animations for when the user does not apply their own.

**Risks:**
* Risk 1
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* Note 1
    * Subnote 1
* Note 2
