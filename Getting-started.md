# Your first export

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/MANUAL.html). Keep edits in the source manual; this wiki copy is generated automatically.

<a id="start"></a>

## Getting started

HandOff uses Blender's compositor File Output inputs to build layered artwork. Socket order determines the output stack.

Designed by Simon Heggie.

Set the destination format in Additional Outputs. Use **Tag Compatibility** to select No Conversion, Spine, Photoshop Generator or OCA / Krita. Use **Check Export Status** to inspect the source Collection mapping and export hierarchy.

For layered OCA animation, enable an **.OCA** destination and use Blender's **Render Animation**. The rendered animation range is published as standard OCA frame sequences with relative image assets. Keep the OCA file beside its image folder. Frame Step becomes exposure holds; Render Image publishes a still. Other document formats continue to publish the final rendered frame.

Use **Retry Export (No Render)** to reconvert compatible cached pixels after changes to names, Collection tags and supported output settings.

The [Tag compatibility](https://github.com/SimonHeggie/HandOff/wiki/Tag-compatibility) reference compares shared functions across ecosystems. Open the relevant topic for syntax, scope and limitations.

<a id="cache"></a>

## Retained jobs

**Clear Cache** removes older retained jobs while preserving the selected Job Folder. Enable **Clear all** to include the selected job. Active jobs are protected. Finished deliverables outside HandOff's cache directory are unaffected.

<a id="oca-artwork"></a>

## OCA artwork

OCA supports individual GP SVG cels and native rendered PNG alternatives. Rasterise Vector Layers selects the rendered representation without duplicating the visible artwork.

[Vector assets and metadata convention](https://github.com/SimonHeggie/HandOff/wiki/OCA-export#oca-vectors) | [Seven OCA controls and positioning](https://github.com/SimonHeggie/HandOff/wiki/OCA-export#oca-controls)

Defaults from the shared OCA policy: Ignore hidden layers: Off, Ignore background layer: On, Trim whitespace: On, Write Spine JSON: On, Write template image: Off, Scale (%): 100.0, Padding (px): 1
