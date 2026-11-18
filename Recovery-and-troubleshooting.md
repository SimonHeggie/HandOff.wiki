# Retry and troubleshooting

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/recovery.html). Keep edits in the source manual; this wiki copy is generated automatically.

Choose a chapter[Your first export](https://github.com/SimonHeggie/HandOff/wiki/Getting-started)[Choose a format](https://github.com/SimonHeggie/HandOff/wiki/Choose-a-format)[Collections and layers](https://github.com/SimonHeggie/HandOff/wiki/Collection-hierarchy)[Export directives](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives)[Layer blend modes](https://github.com/SimonHeggie/HandOff/wiki/EXR-suffixes-and-blending)[Animation (.OCA)](https://github.com/SimonHeggie/HandOff/wiki/OCA-export)[Vector artwork (.SVG)](https://github.com/SimonHeggie/HandOff/wiki/SVG-and-vector-artwork)[Deliver fonts](https://github.com/SimonHeggie/HandOff/wiki/Fonts)[Retry and troubleshooting](https://github.com/SimonHeggie/HandOff/wiki/Recovery-and-troubleshooting)[PSD/PSB colour and precision](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB-colour)[Naming compatibility](https://github.com/SimonHeggie/HandOff/wiki/Tag-compatibility)[Spine naming reference](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives)[Photoshop Generator names](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator)[OpenEXR channels](https://github.com/SimonHeggie/HandOff/wiki/OpenEXR-channels)[Sources and credits](https://github.com/SimonHeggie/HandOff/wiki/Sources-and-credits)
<a id="retry"></a>

## Changed export settings? Try the cache first

1. Open **Backend / Recovery**.
2. Select the retained **Job Folder** for the render you want.
3. Change the supported output settings, names or Collection tags.
4. Choose **Retry Export (No Render)** and wait for conversion.

**Expected result:** a new deliverable from the retained render, without rerendering the scene. Compatible vector sources may be refreshed where the writer supports it.

<a id="render-again"></a>

## Render again when the source changed

Changed pose, lighting, geometry, source pixels or an uncaptured animation frame requires a new render. Retry does not manufacture missing cache images.

<a id="problems"></a>

## Find the next useful action

| What you see | What to check next |
| --- | --- |
| Exporting assets… | Conversion follows rendering. Check the selected output path and wait for a completion status. |
| Export failed / partial | Expand Diagnostics and read the first relevant error. Keep the retained job and conversion log. |
| Pillow/dependency unavailable | Install the complete platform-compatible HandOff ZIP. Restart Blender; do not substitute the GitHub source archive. |
| An OCA asset is missing after moving it | Move the entire project and preserve the relative asset directories. |
| Artwork is flattened unexpectedly | Turn off Flatten Image; check whether a source Collection has .merge. |
| A vector remains pixels | Check the camera, Film Transparent, Rasterise Vector Artwork, and unsupported compositor/material effects. |
| A group label looks different in Krita | Check the actual exported metadata and another reader before changing Collection tags. |

<a id="cache"></a>
Clear Cache safely

**Clear Cache** removes older retained jobs but preserves the selected job. **Clear all** includes the selected job. Active jobs are protected. Finished deliverables outside the cache are unaffected.
