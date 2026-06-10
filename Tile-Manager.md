## System Summary
The Tile Manager handles the placing and deleting of tiles, whether by the Brush or Box Brush tools.
***

## Connected Systems
_List of connecting/parent/subsystems._

**Connecting Systems:**
* [Editor Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Editor-Manager)
* [Tool Manager](https://github.com/superwhack/levelsmith-platformer/wiki/Tool-Manager)

***

## Related Controls
_List of related controls._

Controls are as listed in the Tool Manager, as this manager simply handles the actual functions after the key presses.

***

## Bugs
_List of known bugs. Be descriptive but keep it brief!_

* No Bugs
***

## Feature List / Breakdown of Features

* **Tools**: Different tools have different functionality, and each behave in their own way as handled by this manager.
  * **Brush**: The Brush tool can be clicked or dragged onto the grid space to create or delete tiles. This tool cannot delete entities, nor edit their properties.
  * **Box Brush**: The Box Brush tool can be dragged on the grid space to fill or delete a specified area. This tool will skip over entities, refusing to fill or delete them.

***

## Future Work / Risks
_List and description of upcoming work/risks._

**Future Work:**
* None


**Risks:**
* None as of right now.
***