# System Summary

The Camera System controls how the game camera behaves in both Editor Mode (`EDIT`) and Play Mode (`PLAY`) using a single `Camera2D` node.

It supports:
- Free camera movement in editor mode (WASD + edge scrolling + panning)
- Smooth player-follow camera in play mode
- Zoom in/out using mouse wheel or + and - key
- level boundary clamping to prevent losing the level view
- State switching through a global game state system

This system replaces multiple camera controllers with a single unified state-based camera.

## Connected Systems
- [Master Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Master-Manager)
- [Player Controller](https://github.com/superwhack/levelsmith-platformer/wiki/Player-Controller)
- [Tiles & Entities](https://github.com/superwhack/levelsmith-platformer/wiki/Tiles-&-Entities)

## Related Controls

### Editor Mode
- `WASD`or arrow keys → Move camera
- Mouse at screen edges → Move camera
- Mouse wheel or + and - keys → Zoom in/out

### Play Mode
- Camera follows player automatically
- No manual input

## Feature List
- Edge scrolling camera movement
- Zoom system with limits
- tilemap boundary clamp
- Automatic tilemap-centering on start

## Future Work / Risks (Global)

- `EDIT` / `PLAY` state switching
- WASD camera movement
- Player-follow camera mode

## Miscellaneous Notes

- System is single-node for simplicity
- State switching is handled externally by `MasterManager`
- Camera assumes a rectangular tilemap level world
- Code follows modular function separation for readability