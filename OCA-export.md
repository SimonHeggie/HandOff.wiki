# Animation (.OCA)

<a id="oca-export"></a>

## Export the rendered frame range

**Goal:** one OCA project with ordered layers and a sequence of frame assets.

1. Add an **.OCA** destination and choose its Directory.
2. Enable **Use Groups** when you need Collection folders. Leave Flatten Image off for separate layers.
3. Set Blender’s animation start, end and frame rate.
4. Use **Render Animation** (Ctrl+F12). Render Image (F12) exports the current still instead.
5. Move or share the **whole project**, including all referenced assets, then import its OCA document in the receiving application.

**Expected result:** each published artwork layer has frames in the rendered range. Other destinations publish the final rendered frame; they do not become animation exporters simply because OCA is enabled.

<a id="oca-trimming"></a>

## Artwork bounds and placement

See [shared cut-out trimming, placement and padding](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/cutouts.html#oca-trimming).

<a id="oca-controls"></a>

## Destination controls

Defaults below come from this source build’s actual property definitions. Saved projects can retain other values. Write Spine JSON is a hidden legacy setting, not an available OCA destination control.

| Control | Default | Use it to |
| --- | --- | --- |
| Don't Generate OCA Parent Folder | Off | Off creates a self-contained Character.oca project folder; on uses the legacy document plus sibling artwork layout. |
| Ignore hidden layers | Off | Omit hidden layers and hidden descendants; otherwise retain their visibility metadata. |
| Ignore background layer | On | Omit only explicitly marked backgrounds. Combined and the bottom layer are not background by assumption. |
| Write template image | Off | Write a reference composite of eligible visible artwork. |
| Use document resolution | Off | Retain full-canvas raster cels without resampling; off allows shared trimming. |
| Scale | 100% | Resize artwork, canvas and positions together. Range: greater than 0% through 400%. Values over 100% enlarge pixels; this is ordinary resampling, not AI detail recovery. |
| Rasterise Vector Layers | Off | Use rendered pixels instead of supported editable vectors. |
| Keep Alternative Artwork | Off | Keep the unselected representation as a companion. |
| Half-float EXR (F16) | Off | For 32-bit destinations only, store half-float EXR artwork. |

<a id="oca-vectors"></a>

## SVG or rendered pixels?

Supported GP sources can produce individual SVG-backed vector layers. Compositor processing or unsupported visual features retain raster output. **Rasterise Vector Layers** requests the rendered representation.

Leave **Keep Alternative Artwork** off for one representation per logical layer. When enabled, extra source/preview files are non-displaying companions, not a second visible layer. Companion folders are HandOff’s convention; they are not required OCA layer types.

<a id="oca-authoring"></a>

<details>
<summary>Advanced OCA authoring and shared artwork</summary>

In View Layer Properties, HandOff OCA Authoring exposes Export Opacity, Frame Opacity, Inherit Alpha, OCA Blend, Keep Independent, Source View Layer, Nested OCA Document and OCA Background. Reference controls include Source Layer ID, Time Offset and Reference Offset. Collection Properties exposes HandOff OCA Group with opacity, alpha inheritance, blend and group isolation. A background layer is marked by the View Layer custom property `handoff_oca_background=True`. These settings author document metadata, not rendered alpha. Confirm importer behaviour before relying on them. Ordinary independent layers are not clones merely because they look alike.

OCA 1.3 does not provide a full Blender rig, interpolated rotation/scale animation or native mask/effect objects. Extra properties used by an importer are extensions, not proof of general OCA compatibility.

</details>

<a id="oca-project"></a>

## Keep asset links intact

A legacy layout places `Character.oca` beside an asset directory named `Character/`. Builds offering project-directory output can use `Character.oca/Character.oca`. The OCA document’s relative file paths determine where its assets belong. Neither layout requires ZIP packaging.

<a id="frame-selection"></a>

## Frame selection

See [shared frame selection and artwork reuse](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/cutouts.html#frame-selection).

<a id="render-optimisation"></a>

See [experimental rendering options](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/cutouts.html#render-optimisation).

<details>
<summary>Timing, precision and disabled renders</summary>

Frame Step becomes exposure duration. Each frame can have different bounds. 8/16-bit PNG and 32-bit floating-point EXR follow the selected depth; verify high precision in your reader. A disabled source uses a compatible previous render when available, otherwise a hidden placeholder. Missing pixels cannot be recovered by changing an export checkbox.

[Retry Export (No Render)](https://github.com/SimonHeggie/HandOff/wiki/Retry-and-troubleshooting) can apply supported current settings to retained frames. A new source render is still needed when the artwork itself changed.

</details>
