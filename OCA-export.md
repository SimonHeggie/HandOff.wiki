# Animation (.OCA)

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/oca.html). Keep edits in the source manual; this wiki copy is generated automatically.

Choose a chapter[Your first export](https://github.com/SimonHeggie/HandOff/wiki/Getting-started)[Choose a format](https://github.com/SimonHeggie/HandOff/wiki/Choose-a-format)[Collections and layers](https://github.com/SimonHeggie/HandOff/wiki/Collection-hierarchy)[Export directives](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives)[Layer blend modes](https://github.com/SimonHeggie/HandOff/wiki/EXR-suffixes-and-blending)[Animation (.OCA)](https://github.com/SimonHeggie/HandOff/wiki/OCA-export)[Vector artwork (.SVG)](https://github.com/SimonHeggie/HandOff/wiki/SVG-and-vector-artwork)[Deliver fonts](https://github.com/SimonHeggie/HandOff/wiki/Fonts)[Retry and troubleshooting](https://github.com/SimonHeggie/HandOff/wiki/Recovery-and-troubleshooting)[PSD/PSB colour and precision](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB-colour)[Naming compatibility](https://github.com/SimonHeggie/HandOff/wiki/Tag-compatibility)[Spine naming reference](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives)[Photoshop Generator names](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator)[OpenEXR channels](https://github.com/SimonHeggie/HandOff/wiki/OpenEXR-channels)[Sources and credits](https://github.com/SimonHeggie/HandOff/wiki/Sources-and-credits)
<a id="oca-export"></a>

## Export the rendered frame range

**Goal:** one OCA project with ordered layers and a sequence of frame assets.

1. Add an **.OCA** destination and choose its Directory.
2. Enable **Use Groups** when you need Collection folders. Leave Flatten Image off for separate layers.
3. Set Blender’s animation start, end and frame rate.
4. Use **Render Animation** (Ctrl+F12). Render Image (F12) exports the current still instead.
5. Move or share the **whole project**, including all referenced assets, then import its OCA document in the receiving application.

**Expected result:** each published artwork layer has frames in the rendered range. Other destinations publish the final rendered frame; they do not become animation exporters simply because OCA is enabled.

![Three real rendered frames with changing artwork and an OCA timeline.](https://raw.githubusercontent.com/SimonHeggie/HandOff/main/handoff/manual/images/animation-frames.png)

A small Blender render/export fixture demonstrates frame order. The artwork can move while each frame keeps its own image bounds.

<a id="oca-trimming"></a>

## Trim whitespace without moving the artwork

**Trim Whitespace** removes pixels outside occupied alpha bounds. The OCA frame stores its centre in document coordinates, so a smaller image stays in the correct place. RGB hidden under zero alpha does not define the occupied area. **Save as Render** controls colour handling, not cropping.

![An actual ForeArm_R export in its full canvas and the same occupied rectangle with smaller bounds.](https://raw.githubusercontent.com/SimonHeggie/HandOff/main/handoff/manual/images/alpha-trimming.png)

Bounds diagram derived from the exported ForeArm_R alpha channel. Dimensions shown here describe this example, not every scene.

<a id="oca-controls"></a>

## Controls in this installed build

This package has **Trim Whitespace**, the shared destination controls and rendered frame sequences. It does not expose the extended seven-control OCA panel or OCA SVG/clone/nested-document authoring. GitHub’s newer source contains additional controls despite using the same version number; follow documentation for the code you installed.

Do not look for a Scale, Padding or Write Spine JSON checkbox in this build. They are not hidden behind Tag Compatibility.

<a id="oca-project"></a>

## Keep asset links intact

A legacy layout places `Character.oca` beside an asset directory named `Character/`. Builds offering project-directory output can use `Character.oca/Character.oca`. The OCA document’s relative file paths determine where its assets belong. Neither layout requires ZIP packaging.

Timing, precision and disabled renders

Frame Step becomes exposure duration. Each frame can have different bounds. 8/16-bit PNG and 32-bit floating-point EXR follow the selected depth; verify high precision in your reader. A disabled source uses a compatible previous render when available, otherwise a hidden placeholder. Missing pixels cannot be recovered by changing an export checkbox.

[Retry Export (No Render)](https://github.com/SimonHeggie/HandOff/wiki/Recovery-and-troubleshooting) can apply supported current settings to retained frames. A new source render is still needed when the artwork itself changed.
