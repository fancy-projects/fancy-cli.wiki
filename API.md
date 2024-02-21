# FANCY Internal API

`api.py` provides all functions that make FANCY work under the hood.

## get_folder_icon()
Retrieves default icon based on OS

## change_hue_to(folder_hue, folder_image)

Shifts the hue of a folder icon image by a specified value or based on a color name.

* **folder_hue**:
    - float: Hue value (degrees) to shift by.
    - str: Color name (case-insensitive). See supported color names below.
* **folder_image**: The folder icon image to modify.

**Return**: The modified folder icon image.

### Supported color names (for 'folder_hue' and 'overlay_icon'):

- `default` (0 degrees, no shift)
- `windows` (-110 degrees, Windows blue-ish)
- `red` (-140 degrees)
- `orange` (-120 degrees)
- `yellow` (-100 degrees)
- `green` (-30 degrees)
- `blue` (15 degrees)
- `indigo` (30 degrees)
- `violet` (60 degrees)
- `purple` (alias for `violet`)
- `pink` (90 degrees)

## color_str_to_hue(color_str)

Converts a color name to its corresponding hue value. Supports the same names as `change_hue_to`.

## overlay_icon(folder_path, icon, output_path, folder_color, size_percent)

Overlays a custom icon onto the folder icon image. Combines all other functions into one.
