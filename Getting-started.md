# Your first export

<a id="first-export"></a>

## Make one layered file first

HandOff turns the image inputs on a Blender **File Output** node into deliverables such as layered PSD, BLEND, SVG and OCA documents.

**Goal:** render once and find a layered document in your chosen folder.

1. **Install:** Preferences → Add-ons → Install from Disk. Select `HandOff-v#.zip`. Enable HandOff.
2. **Open the Compositor.** Connect the artwork images you want to a File Output node. A Render Layers node supplies each source image.
3. **Select that File Output node.** Open its Node sidebar, expand **HandOff - Additional Exports** and switch **HandOff** on.
4. **Add one destination.** Press **Add Format Output**, select **.PSD**, and choose its **Directory**. Enable **Use Groups** to retain Collection folders. Leave **Flatten Image** off for separate layers.
5. **Check the result before rendering.** Open **Additional Output Paths** and use **Check Export Status** to review the path and layer grouping.
6. **Render an image (F12).** Wait for conversion to finish, then open the PSD from the displayed path.

**Expected result:** a PSD containing the connected artwork. The native File Output continues writing its own configured files.

![Hatshepsut artwork flowing through compositor inputs to PSD, SVG and OCA deliverables.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/export-workflow.png)

*Workflow diagram using an actual Hatshepsut export. It is not a Blender UI screenshot.*

<a id="next-step"></a>

## Choose your next task

- [Put layers into useful folders.](https://github.com/SimonHeggie/HandOff/wiki/Collection-hierarchy)
- [Choose a different deliverable.](https://github.com/SimonHeggie/HandOff/wiki/Choose-a-format)
- [Export a layered still or PSD animation.](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB-colour)
- [Export an OCA animation.](https://github.com/SimonHeggie/HandOff/wiki/OCA-export)
- [Fix a failed export or retry cached pixels.](https://github.com/SimonHeggie/HandOff/wiki/Retry-and-troubleshooting)
