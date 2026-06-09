## System Summary
Tool Button is a [type variation](https://docs.godotengine.org/en/stable/tutorials/ui/gui_theme_type_variations.html) of the Global Theme resource. It applies styling specifically for buttons used in the editor toolbar.

***

## Connected Systems

**Connecting Systems:**
* [Global Theme](https://github.com/superwhack/levelsmith-platformer/wiki/Global-Theme)

**Subsystems:**
* None

***

## Related Controls

Theme resources and their type variations do not directly affect the inputs for the UI they apply styles to.

***

## Bugs

* The type variation does not apply correctly if the icon in the button is smaller than 72px by 72px, or if the icon doesn't have a 1:1 width to height ratio.
* Currently the type variation is not designed to support buttons with text, so adding text might cause bugs.
***

## Feature List / Breakdown of Features

**Button Styling:**
* Adds a maximum size for button icons
* Applies a default color and margins unique from other buttons in the Global Theme
* Defines behavior for hover, click, and focus interactions

***

## Future Work / Risks

**Future Work:**
1. None

**Risks:**
* None
***

## Miscellaneous Notes

* No notes
