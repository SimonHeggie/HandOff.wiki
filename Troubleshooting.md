# Troubleshooting

Start with Check Export Status and the Diagnostics section of the panel. Most problems show up there with the layer's name.

<a id="where-to-look"></a>

## Where to look

- **The status line** under the outputs shows the last export's result.
- **Diagnostics** (click to open) lists notices from the last export, the last Sync Inputs and Check Export Status.
- **Additional Output Paths** lists every file each output writes.
- For more detail, start Blender from a terminal: HandOff prints each step there, prefixed with `[HandOff]`.

<a id="problems"></a>

## Common problems

| What you see | What to do |
| --- | --- |
| No HandOff panel on the File Output node | Check the add-on is enabled, select the File Output node, press `N` and open the **Node** tab. The panel is below Blender's own node panels. |
| Nothing is exported after rendering | Click the **HandOff** button so it is on, check each output's on/off icon, and render with F12 or Ctrl+F12. |
| "Export dependency missing" | You installed GitHub's source download. Install the release ZIP instead and restart Blender. |
| Layers in the wrong order | Reorder the File Output node's inputs. They run top to bottom. |
| A folder appears twice | Another layer sits between two members of that Collection. Reorder inputs so they are together. See [Layers, folders and order](https://github.com/SimonHeggie/HandOff/wiki/Layers-folders-and-order#split-folders). |
| A layer is in the wrong folder or at the top level | Its View Layer renders Collections from several branches. Exclude the extra Collections, or put a folder path in the input name. |
| Everything is flattened | Turn off **Flatten Image**, and check for a `.merge` tag on a Collection. |
| Vectors arrived as pixels | Check the camera is orthographic, Film Transparent is on, the input is connected straight from Render Layers, and Rasterise Grease Pencil is off. See [Editable vectors](https://github.com/SimonHeggie/HandOff/wiki/Vectors-text-and-fonts#requirements). |
| A notice says a layer is fully transparent | The View Layer rendered nothing. Check its Collections are included and visible for rendering, and that nothing is a holdout, then render again. |
| Grease Pencil artwork comes out dark or black | The object has **Use Lights** on and the scene has no lights. For flat artwork, turn Use Lights off on the Grease Pencil object, then render again. |
| A blend looks different from Blender | Read the export notices: the mode may have been approximated for that format. See [Blend modes](https://github.com/SimonHeggie/HandOff/wiki/Blend-modes#by-format). |
| An OCA or linked PSD is missing images after moving it | Move the whole project folder, including the image or assets folder. |
| The export is "held" | Not enough free memory. Close other apps, then Re-Export. See [Waiting for memory](https://github.com/SimonHeggie/HandOff/wiki/Re-Export-and-the-cache#memory). |
| A colour label looks different in Krita | Apps show labels differently, especially on folders. Check in a second app before changing Collection colours. |

<a id="known-issues"></a>

## Known issues in this version

- Linked PSD Smart Objects (Link Vector Files) have not been tested in Photoshop.

<a id="report"></a>

## Report a problem

Open an issue on the [project page](https://github.com/SimonHeggie/HandOff/issues) with the HandOff version, your Blender version, the export notices and, if you can, the job folder's `result.json`.
