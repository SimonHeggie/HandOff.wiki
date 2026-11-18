# Your first export

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/MANUAL.html). Keep edits in the source manual; this wiki copy is generated automatically.

Choose a chapter[Your first export](https://github.com/SimonHeggie/HandOff/wiki/Getting-started)[Choose a format](https://github.com/SimonHeggie/HandOff/wiki/Choose-a-format)[Collections and layers](https://github.com/SimonHeggie/HandOff/wiki/Collection-hierarchy)[Export directives](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives)[Layer blend modes](https://github.com/SimonHeggie/HandOff/wiki/EXR-suffixes-and-blending)[Animation (.OCA)](https://github.com/SimonHeggie/HandOff/wiki/OCA-export)[Vector artwork (.SVG)](https://github.com/SimonHeggie/HandOff/wiki/SVG-and-vector-artwork)[Deliver fonts](https://github.com/SimonHeggie/HandOff/wiki/Fonts)[Retry and troubleshooting](https://github.com/SimonHeggie/HandOff/wiki/Recovery-and-troubleshooting)[PSD/PSB colour and precision](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB-colour)[Naming compatibility](https://github.com/SimonHeggie/HandOff/wiki/Tag-compatibility)[Spine naming reference](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives)[Photoshop Generator names](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator)[OpenEXR channels](https://github.com/SimonHeggie/HandOff/wiki/OpenEXR-channels)[Sources and credits](https://github.com/SimonHeggie/HandOff/wiki/Sources-and-credits)
<a id="first-export"></a>

## Make one layered file first

HandOff turns the image inputs on a Blender **File Output** node into deliverables such as a layered PSD, SVG or OCA animation.

**Goal:** render once and find a layered document in your chosen folder.

1. **Install and enable HandOff.** Use the complete installable ZIP in Blender Preferences, not GitHub’s source ZIP. Restart Blender after an upgrade.
2. **Open the Compositor.** Connect the artwork images you want to a File Output node. A Render Layers node supplies each source image.
3. **Select that File Output node.** Open its Node sidebar and expand **HandOff - Additional Exports**.
4. **Add one destination.** Press **+**, select **.PSD**, and choose its **Directory**. Enable **Use Groups** to retain Collection folders. Leave **Flatten Image** off for separate layers.
5. **Check the result before rendering.** Open **Additional Output Paths** and use **Check Export Status** to review the path and layer grouping.
6. **Render an image (F12).** Wait for conversion to finish, then open the PSD from the displayed path.

**Expected result:** a PSD containing the connected artwork. The native File Output continues writing its own configured files.

![Hatshepsut artwork flowing through compositor inputs to PSD, SVG and OCA deliverables.](https://raw.githubusercontent.com/SimonHeggie/HandOff/main/handoff/manual/images/export-workflow.png)

Workflow diagram using an actual Hatshepsut export. It is not a Blender UI screenshot.

<a id="next-step"></a>

## Choose your next task

- [Put layers into useful folders.](https://github.com/SimonHeggie/HandOff/wiki/Collection-hierarchy)
- [Choose a different deliverable.](https://github.com/SimonHeggie/HandOff/wiki/Choose-a-format)
- [Export an animation.](https://github.com/SimonHeggie/HandOff/wiki/OCA-export)
- [Fix a failed export or retry cached pixels.](https://github.com/SimonHeggie/HandOff/wiki/Recovery-and-troubleshooting)

What can stay at its default?

Leave **Tag Compatibility** on **No Conversion** unless another tool requires specific naming. You do not need Spine tags, Photoshop Generator expressions or XML knowledge for a first export.

**Completion Chime Volume** is optional. Zero disables sound loading. Detailed diagnostics stay folded away until needed.
