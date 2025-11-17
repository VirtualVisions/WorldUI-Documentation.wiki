## Styling

Styling in WorldUI is tiered into three separate parts:

-   UI Style Settings: Storage for the currently active visual styling.
-   UI Style Palette: A selection of pre-existing colors and themes.
-   UI Style Library: Specific rules for colors and styles when used on in-scene components.

The Settings aren't necessary for the end-user, but are accessible through the `ProjectSettings > WorldUI`.
The Palette has various colors predefined for most UI needs.

The Style Library is a bit more complicated. This has "Base Styles" and "Compound Styles", which are built out of the Base Styles.
Image Styles contain a color, a sprite, and the PizelsPerUnitMultiplier.
If a sprite is provided, this style will overwrite an existing one on the component, but will use the existing one if none is provided on the style.
Label Styles contain a Color, a TextMeshPro Font Asset, and a Font Size.
Selectable Styles control what happens when a "Selectable" (such as a Button, a Dropdown, a Slider, etc.) is hovered over, clicked, and more.

Compound styles are a combination of the Image, Label, and Selectable styles.
These are used for Buttons, Toggles, Sliders, Scrollbars, and Dropdowns.
Those are selectable from a dropdown on their corrosponding components:

-   UI Style Button
-   UI Style Dropdown
-   UI Style Image
-   UI Style Label
-   UI Style Scrollbar
-   UI Style Slider
-   UI Style Toggle

Custom implementations can be made by inheriting from "BaseUiStyleComponent" from the "Vowgan.WorldUI.Styling" namespace.