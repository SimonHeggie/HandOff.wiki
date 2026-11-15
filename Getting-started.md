# Getting started

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/MANUAL.html). Keep edits in the source manual; this wiki copy is generated automatically.

<a id="start"></a>

## Getting started

HandOff uses Blender's compositor File Output inputs to build layered artwork. Socket order determines the output stack.

Designed by Simon Heggie.

Set the destination format in Additional Outputs. Use **Tag Compatibility** to select No Conversion, Spine, Photoshop Generator or OCA / Krita. Use **Check Export Status** to inspect the source Collection mapping and export hierarchy.

For layered OCA animation, enable an **.OCA** destination and use Blender's **Render Animation**. The rendered animation range is published as standard OCA frame sequences with relative image assets. Keep the OCA file beside its image folder. Frame Step becomes exposure holds; Render Image publishes a still. Other document formats continue to publish the final rendered frame.

For OCA, the document's layer arrays determine stacking order; exported frame assets use names such as `Hood_FG_00000.png` without a separate layer-order prefix. OCA and SVG outputs offer **Trim Whitespace**, on by default. It removes only fully zero RGBA borders from frame images or embedded PNG fallbacks while preserving their document coordinates and original canvas dimensions. Nonzero RGB values under transparent pixels are preserved; turn this option off if full-size image assets are needed.

Use **Retry Export (No Render)** to reconvert compatible cached pixels after changes to names, Collection tags and supported output settings.

The [Tag compatibility](https://github.com/SimonHeggie/HandOff/wiki/Tag-compatibility) reference compares shared functions across ecosystems. Open the relevant topic for syntax, scope and limitations.

<a id="cache"></a>

## Retained jobs

**Clear Cache** removes older retained jobs while preserving the selected Job Folder. Enable **Clear all** to include the selected job. Active jobs are protected. Finished deliverables outside HandOff's cache directory are unaffected.
