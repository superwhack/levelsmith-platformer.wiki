## System Summary
_Descriptive summary of what the system is and what it does._

A script that handles the image related aspects of the asset manager.
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Asset Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Asset-Manager)

***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* Bug 1
* Bug 2
***

## Feature List / Breakdown of Features
_List of features and descriptions within system._

**Image Loading:**
* Users can load an image from their file system
* This loaded image gets copied to their project's file system
* This loaded image gets added to the tileset in place of whichever tile it is replacing

**Image Previewing:**
* Users can preview a selected image
* This will allow them to see what their image will look like in the project
***

## Important Variables
_Name the most important variables, their type, and what their purpose is_

* **`mainTileMap: TileMapLayer`** = Reference to the main tile map for the purposes of switching the tile textures.
* **`tileTypes : Array[String]`** = Array of all of the tile types in the project. There is also one for props.


## Important Functions
_Name of the most important functions, their parameters, and what they do._

* **`func refresh_images() -> void`**: Refreshes all of the images in the projects.
* **`func change_tile_texture(sourceID : int, newImage : Image, tileMap : TileMapLayer) -> void`**: Changes the texture of the tile at sourceID to a different texture.
* **`func replace_image(newImagePath : String) -> void`**: Replaces the currently selected image with the image chosen by a user.
* **`func reset_image() -> void`**: Resets the currently selected image back to its default.



***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
1. Making the goal image swappable

**Risks:**
* Risk 1
***

## Miscellaneous Notes
_A place for miscellaneous notes pertaining to this system._

* Note 1
    * Subnote 1
* Note 2
