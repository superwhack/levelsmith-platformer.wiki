# Adding Objects

All objects are stored in `TileSet.tres`, where they are given an ID and data depending on their type.

<img width="480" height="247" alt="image" src="https://github.com/user-attachments/assets/efc91936-f383-436e-826d-a823b179cad2" />

Additionally, object IDs are stored as enum values in `Global.gd.`

<img width="193" height="516" alt="image" src="https://github.com/user-attachments/assets/435866c3-6bd8-4540-a15d-a3d802f79207" />

To add an object, create a new "tile" in the tile set, and ensure its ID is unique from other objects. (READ BELOW FOR ID RULES ON SPECIFIC OBJECT TYPES)

## Adding Tiles
* Tiles have IDs between 0 and 500.
* Tiles must be added using an atlas source, which is a simple image of the tile. Images of tiles should be in `res://Assets/Defaults/Assets/Sprites/Tiles.`
* Tiles must have a single alternative variant with a dark/red modulate. This will take effect when hovering on an invalid slot using the tile.
* Tiles must have a hitbox, created using Physics Layer 0, as well as a custom data layer called "name" which is simply the name of the tile. This can be used to add unique behavior when the player is standing on a certain tile.

<img width="688" height="211" alt="image" src="https://github.com/user-attachments/assets/fb5d00c3-abf3-41a9-b37f-844f2a97f0db" />

<img width="688" height="203" alt="image" src="https://github.com/user-attachments/assets/6bc8994a-26b5-4594-b9ab-504492d3b4c3" />

## Adding Entities
* Entities have IDs between 500 and 600.
* Entities must be added using a scene collection source. This allows entire scenes to function as tiles in the tile map.
* Entities always have animations rather than static images. Store images for entities in `res://Assets/Sprites/Entities`, create a folder for a new entity, and create subfolders for each of the entity's animations. All images pertaining to an animation should be in that respective animation's subfolder.

* Entities should have a "preview" variant in `Scenes/Preview` that's a script-less image of the entity. This prevents the preview from interacting with the main tile map via collision.
* Preview variants of entities should be added as alternative tiles to the main entity with an ID of **2**.

## Entity Properties

## Adding Props
* Props have IDs of at least 600.
* Props must be added using an atlas source, similarly to tiles. Images of props should be in `res://Assets/Defaults/Assets/Sprites/Props`.
* Props will have 7 alternative tiles, with 8 total variants.
   * Props with IDs 0 to 3 will have a z-index of 1, being in the foreground.
   * Props with IDs 4 to 7 will have a z-index of -1, being in the background.
   * The 4 variants of props act as rotations in the clockwise direction. 

<img width="838" height="119" alt="image" src="https://github.com/user-attachments/assets/ad172405-a1e6-46f9-841a-f7394509ec34" />

   * IDs 1 and 5 will be rotated 90° clockwise. Enable "Flip H" and "Transpose."
   * IDs 2 and 6 will be rotated 180°. Enable "Flip H" and "Flip V."
   * IDs 3 and 7 will be rotated 270° clockwise. Enable "Flip V" and "Transpose."

## Adding Object Buttons

In the editor state, objects have respective buttons to allow the user to select them.

<img width="552" height="63" alt="image" src="https://github.com/user-attachments/assets/f9954a86-70fd-4328-aab2-2db21a986e19" />

These buttons are stored in `TileSwitch.tscn` and divided into sections based on the object type.

<img width="279" height="255" alt="image" src="https://github.com/user-attachments/assets/642bda9e-77ce-4c01-bc72-6dcb81c62294" />

Each section contains a list of buttons, based on the template scene `TilebarButton.tscn.` To add a new button, add an instance of this scene to the appropriate section, and fill all the exported variables using the inspector.

<img width="327" height="219" alt="image" src="https://github.com/user-attachments/assets/96c9581a-d6df-49be-8c77-511142b86978" />

* This Item ID: Set this to the ID of the object this button pertains to.
* Tilebar: Drag the root Control node into this field.
* Is Texture Updating: Enable to ensure this button's texture updates with custom assets (MORE INFO BELOW)
* Entity Name: Fill in to make this compatible with swapping animations (MORE INFO BELOW)
* Button Type: Set to Tile, Entity or Prop appropriately.
* Button Image: Automatically set to this object's child TextureRect. Do not modify.

## Hotkey Compatibility

All hotkey inputs for selecting objects are handled in `HotkeyManager.gd`. To add a hotkey, ensure the appropriate key input exists. (Currently, keys 1 to 9 have select inputs.) Then, in the appropriate section, add an elif statement for selecting the newly added button using the next free index of the button array.

<img width="519" height="361" alt="image" src="https://github.com/user-attachments/assets/9cd357a7-49f1-4e3c-b5f7-dcd5fb523494" />

The button arrays are automatically populated if the tilebar button was properly added to the scene. (See _Adding Object Buttons_)

## Miscellaneous Behavior

# Asset Swapping

To add compatibility with the asset manager (and allow an object to have its asset swappable,) different steps are taken for each object type.

## Tile & Prop Image Swapping

To make a tile or prop compatible with image swapping, simply add it to the appropriate string array in `ImageSwapping.gd`.

<img width="775" height="89" alt="image" src="https://github.com/user-attachments/assets/94f3fe4f-02a4-4349-9464-219c5f708463" />

## Entity Animation Swapping

To make an entity compatible with animation swapping, complete the following steps:
1. Add a string array at the top of 'AnimationSwapping.gd', named "(entityType)Animations", full of the names of its animations.
2. In the create_file_tree() function within 'AssetManager.gd', add a for loop for your new entity following the same pattern as the others. Make a directory at "(assets folder filepath)/Animations/EntityName/(animation name)".
3. At the top of 'AnimationManager.gd', add an array of AnimatedSprite2D called "entityNameSprites" along with an AnimatedSprite2D called "entityNameTemplateSprite". The array holds all of the sprites for that entity within the level to switch out their sprites. The template sprite holds the up to date sprite based on the animations added for quicker loading. Add the array to the "allAnimatedSprites" array.
4. In the create_template_sprites() function within 'AnimationManager.gd', add the animations to the template sprite the same way the others within this function have. Set the "entityNameTemplateSprite" to a new AnimatedSprite2D, set its sprite_frames to new SpriteFrames. For each animation that the entity should have, add the animation and set the animation's loop mode to none if it should only play once. set the current animation of the template sprite to whichever should be shown in the edit state. Be sure to remove the sprite_frames' default animation.
5. In the update_animation_fps() function in 'AnimationManager.gd', add a check for if the animationName contains a string unique to your animation, if it does, call set_animation_speed() on the template sprite to change the animation to a different fps.
6. Do a similar step for the get_animation_fps() function within 'AnimationManager.gd', but be sure to use get_animation_speed() rather than set_animation_speed().
7. In the get_all_sprites() function within 'AnimationManager.gd', add a for loop to add all animated sprites within the scene to your array of sprites (Your entity MUST be part of a group that can be iterated through).
8. In the get_default_animation_by_name() function in 'AnimationManager.gd', add a check for if the animation name has a string unique to the new animation, set the entityName to the name of the new entity.
9. In the refresh_animations() function in 'AnimationManager.gd', iterate through all sprites within the new array, and set their sprite_frames to that of the template sprite.
10. In the update_template_sprites() function within 'AnimationManager.gd', iterate through all animations within the template sprite, and call replace_animation_by_name on the template sprite's animation
11. In the "animations" section within the make_new_level() function in 'ImportExportManager.gd', add the new animations and set their default fps to 8.0.
12. In the "animations" section within the export_level() function in 'ImportExportManager.gd', add the new animations following the same format as the rest.
