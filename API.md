# FANCY Internal API

`api.py` provides all functions that make FANCY work under the hood. You usually shouldn't need to use these, but they are here if you need them for some reason.

## `get_folder_icon()`
Retrieves default icon based on OS

## `change_hue_to(folder_hue, folder_image)`

Shifts the hue of a folder icon image by a specified value or based on a color name.

* **folder_hue**:
    - float: Hue value (degrees) to shift by.
    - str: Color name (case-insensitive). See supported color names below.
* **folder_image**: The folder icon image to modify.

**Return**: The modified folder icon image.

### Supported color names (for 'folder_hue' and 'overlay_icon'):

- `default` (light blue)
- `windows` (light brown)
- `red`
- `orange`
- `yellow`
- `green`
- `blue`
- `indigo`
- `violet`
- `purple` (alias for `violet`)
- `pink`

## `color_str_to_hue(color_str)`

Helper function that is used in `change_hue_to`

## `overlay_icon(folder_path, icon, output_path, folder_color, size_percent)`

Overlays a custom icon onto the folder icon image. Combines all other functions into one.
