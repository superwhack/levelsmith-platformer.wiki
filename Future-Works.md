# Future Work

## Hitbox Switching

### Overview

Hitbox Switching allows level designers to choose between **Small**, **Medium**, and **Large** collision shapes for both the player and enemies directly from the Asset Manager. This feature gives creators more control over gameplay difficulty and character behavior without modifying code. A built-in preview ensures that the selected hitbox accurately represents the collision area before it is applied. All instances of the selected entity should automatically update when the hitbox is changed, ensuring consistency throughout the level.

### Planned Implementation

- Create reusable `RectangleShape2D` resources for:
  - Small, Medium (current), and Large player hitboxes.
  - Small, Medium (current), and Large enemy hitboxes.
- Add a hitbox size dropdown to the Asset Manager.
- Create a preview overlay that copies the dimensions of the selected `RectangleShape2D`.
- Position the preview by copying the collider's transform relative to the entity sprite.
- Add a toggle to show or hide the hitbox preview.
- Apply hitbox changes to every instance of the selected entity.
- Update raycast logic so it automatically works with different collider sizes instead of assuming fixed dimensions.
- Ensure no hitbox completely fills a tile to avoid collision issues.

---

## Alternative Win Conditions

### Overview

Alternative Win Conditions expand the existing goal system by allowing goals to require more than simply reaching the exit. Designers will be able to create objectives such as collecting a certain number of coins, defeating a specified number of enemies, or completing the level within a time limit. Each goal can have different requirements, allowing multiple objectives within a single level. Goals that are not yet satisfied appear visually disabled, providing players with clear feedback about remaining objectives.

### Planned Implementation

- Add a property menu for Goal entities.
- Add a dropdown to select the goal type.
- Display additional editable properties depending on the selected goal:
  - Coin requirement
  - Enemy defeat requirement
  - Time limit
- Implement the goal logic in the Goal script.
- Display incomplete goals with reduced opacity.
- Show a popup explaining why a goal cannot yet be completed.
- Display the level objectives when gameplay begins.
- Save and load all goal properties through Import/Export.
- Automatically fail levels when all timer goals have expired and no other goal types remain.
- Allow custom goal names that appear on the completion screen.

---

## Level Background

### Overview

The Level Background system allows designers to customize the visual backdrop of each level using the Asset Manager. Rather than every level sharing the same appearance, creators can select different background images to better match the level theme. In the future, the system may also support scrolling backgrounds that move independently of gameplay, creating a parallax effect.

### Planned Implementation

- Display a background image behind the level.
- Allow the Asset Manager to select different backgrounds.
- Include a default background for new levels.
- Implement scrolling/parallax backgrounds that move with the camera.

---

## Sound Level Adjustment

### Overview

Sound Level Adjustment gives creators control over the playback volume of individual sounds directly from the Asset Manager. Instead of requiring hardcoded volume values, sound levels become editable project data that can be saved with the level. This allows balancing audio without modifying scripts.

### Planned Implementation

- Add a volume slider to the Asset Manager.
- Connect the slider to the `AudioManager` sound level dictionary.
- Export sound level settings with level data.
- Import sound level settings when loading levels.

---

## Tile Settings *(Mostly Complete – Awaiting Review)*

### Overview

Tile Settings allow designers to customize the behavior of special tiles through the Level Settings menu. Instead of relying on fixed values, gameplay properties such as bounce strength can be adjusted per level. These settings become part of the level data and affect gameplay for both players and applicable enemies.

### Planned Implementation

- Re-enable the Tile Settings section in the Level Settings menu.
- Update the sliders to match the project's standard UI style.
- Save tile settings through Import/Export.
- Apply settings to player interactions.
- Apply bounce-related settings to enemies.
- Clamp slider ranges to prevent unreasonable gameplay values.

---

## Health Pickup

### Overview

The Health Pickup introduces a collectible item that restores lost player health during gameplay. It is intended to support longer or more difficult levels by giving players opportunities to recover without restarting. The design also leaves room for future expansion into a more general power-up system.

### Planned Implementation

- Create a placeholder sprite.
- Add the pickup to the entity palette.
- Make it placeable within the editor.
- Prevent it from acting as a normal collision object.
- Restore one missing health when collected.
- Add player functionality for health restoration.
- Support Import/Export.
- Add an option to fully restore health.
- Potentially merge it into a generic power-up entity with selectable behaviors.

---

## Controller Support

### Overview

Controller Support aims to make both the editor and gameplay fully usable with a gamepad. Although primarily designed for mouse and keyboard, supporting controllers would improve accessibility and better prepare the project for potential Steam releases. The goal is for every major workflow to be navigable without requiring a mouse.

### Planned Implementation

- Identify every action that requires controller input.
- Add controller mappings for all editor and gameplay functions.
- Implement controller navigation throughout the UI.
- Ensure menu selections and property menus clearly highlight the currently selected option.
- Test all major editor workflows using only a controller.