## System Summary
_Descriptive summary of what the system is and what it does._

A script that handles the audio related aspects of the asset manager.
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Asset Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Asset-Manager)
* [Audio Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Audio-Manager)

***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* None
***

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Audio Loading:**
* Users can load an audio file from their file system
* This loaded audio file gets copied to their project's file system
* This loaded audio file gets used whenever the audio should be played

**Audio Previewing:**
* A user can preview the audio asset by playing and pausing it, and scrolling through it.
***

## Important Variables
_Name the most important variables, their type, and what their purpose is_

* **`audioTypes : Array[String]`** = An array of the names of all of the audio assets within the project.
* **`previewAudioPlayer : AudioStreamPlayer`** = The player that plays the audio for previewing within the Asset Manager

## Important Functions
_Name of the most important functions, their parameters, and what they do._

* **`func load_preview_audio() -> void`**: Loads the preview audio to have the file currently in the selected audio folder
* **`func replace_audio(newAudioPath : String) -> void`**: Removes the currently loaded audio asset and copies the file from the newAudioPath to the user folders
* **`func reset_audio() -> void`**: Removes the currently loaded audio asset, reverting to default


***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
* N/A

**Risks:**
* N/A
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* N/A