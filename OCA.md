# OCA

OCA is an open format for layered animation. HandOff writes an OCA project: one document plus a folder of images, which Krita and other OCA apps can import with timing intact.

<a id="when"></a>

## When to use it

- An animator will continue in **Krita** (with the OCA importer) or another app that reads OCA.
- You want each drawing as a separate image with its timing, for a game engine or a cut-out pipeline.

<a id="setup"></a>

## Set it up

![The HandOff panel with an OCA output expanded, showing the OCA options: Don't Generate OCA Parent Folder, Ignore hidden layers, Ignore background layer, Write template image, Use document resolution, Scale, Rasterise Grease Pencil and Keep Alternative Artwork.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/screens/panel-oca.png)

*An OCA output and its options.*

1. Add an output and set **File Format** to **.OCA**.
2. Set the frame range and frame rate, then press `Ctrl`+`F12`. (F12 writes a one-frame OCA.)
3. Move or send the whole `Character.oca` folder. The document finds its images by relative path.

<a id="options"></a>

### Options

| Control | Default | What it does |
| --- | --- | --- |
| **Don't Generate OCA Parent Folder** | Off | Writes the OCA file and its folders straight into Directory instead of inside a <name>.oca folder. |
| **Ignore hidden layers** | Off | Leaves out hidden layers instead of exporting them hidden. |
| **Ignore background layer** | On | Leaves out a View Layer you marked as the OCA background. |
| **Write template image** | Off | Also writes a PNG of the whole picture. |
| **Use document resolution** | Off | Stores every image at full canvas size instead of trimmed. |
| **Scale** | 100% | Scales images, canvas and positions together. Enlarging does not add detail. |
| **Rasterise Grease Pencil** | Off | Uses rendered images instead of SVG drawings for Grease Pencil. |
| **Keep Alternative Artwork** | Off | Keeps the other version (PNG or SVG) of each drawing as a companion file. |
| **Half-float EXR (F16)** | Off | At 32-bit, stores EXR images as half float to save space. |
| **Keep Single GP Layer Groups** | Off | Keeps a group for a Grease Pencil object's only layer. |
| **Number Unchanging Drawings** | Off | Adds a frame number to layers that never change (Hood.png becomes Hood_00000.png). |

<a id="result"></a>

## What you get

The example scene's 12-frame animation, exactly as written:

```
Character.oca/
  Character.oca              the OCA document (JSON)
  Character_meta.json        HandOff's extra information
  Background/Background.svg
  Character/Body/Body_00001.svg
  Character/Body/Body_00005.svg
  Character/Head/Head_00001.svg
  Character/Head/Head_00005.svg
  FX/Glow/Glow.svg
  FX/Shadow.svg
```

The example is drawn with Grease Pencil, so each drawing is an SVG; other artwork is stored as PNG images. Folders follow your Collections. Twelve frames of Body need only two drawings because frames 9 to 12 reuse the first drawing; see [Frame reuse](https://github.com/SimonHeggie/HandOff/wiki/Animation-and-frame-reuse#frame-reuse). Each drawing is trimmed and stores its position on the canvas.

Inside the document, names must be unique, so where a folder and its layer share a name one of them gets `(2)` after it. Where a folder holds only one SVG drawing and only carries that drawing's blend mode, the drawing takes the blend and the folder is left out, as with `FX/Shadow.svg` above. With **Don't Generate OCA Parent Folder** on, the document and image folders go straight into your Directory instead, as older versions did.

![Three cropped left-forearm PNG drawings on consecutive OCA frames, with one head PNG held across the frame range.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/showcase/hatshepsut-oca-exposures.webp)

*The Hatshepsut OCA package carries three cropped forearm cels and one held head drawing. The frame labels and exposure lengths come from the exported OCA document.*

<a id="vectors"></a>

## Grease Pencil as SVG or images

Grease Pencil drawings that HandOff can convert can be stored as SVG vector layers; the rest are images. **Rasterise Grease Pencil** always uses images. **Keep Alternative Artwork** also keeps the other version of each drawing as a companion file; it is not shown as a second layer.

<a id="authoring"></a>

## OCA layer and folder settings

OCA can store opacity, blend mode and other settings separately from the pixels. HandOff adds two panels for them, both closed by default.

![The HandOff - OCA Authoring panel in View Layer Properties with Export Opacity, Frame Opacity, Inherit Alpha, OCA Blend, Keep Independent, Source View Layer, Nested OCA Document and OCA Background.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/screens/oca-layer.png)![The HandOff - OCA Group panel in Collection Properties with Export Opacity, Inherit Alpha, OCA Blend and Isolate Group.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/screens/oca-collection.png)

*Left: View Layer Properties > HandOff - OCA Authoring. Right: Collection Properties > HandOff - OCA Group.*

| Setting | Where | What it does |
| --- | --- | --- |
| Export Opacity | View Layer, Collection | Layer or folder opacity in the OCA file, on top of the rendered transparency. |
| Frame Opacity | View Layer | Opacity per frame. You can keyframe it. |
| Inherit Alpha | View Layer, Collection | Clips the layer to the layers below it, like Krita's Inherit Alpha. |
| OCA Blend | View Layer, Collection | Sets any OCA blend mode directly. From Source uses the blend tag or folder rule. |
| Isolate Group | Collection | Blends inside the folder do not reach layers below it. |
| Keep Independent | View Layer | Stops HandOff turning this layer into a clone of another layer that shares its Grease Pencil data. |
| Source View Layer | View Layer | Makes this layer a clone of another View Layer. Time Offset and Reference Offset (px) shift it in time and position. |
| Nested OCA Document | View Layer | Brings in another OCA document as this layer. Its images are copied into the project. Source Layer ID picks one layer from it. |
| OCA Background | Scene (shown in the View Layer panel) | The document's background colour. Zero alpha is transparent. |

To mark a View Layer as the background layer, give it the custom property `handoff_oca_background` set to True. **Ignore background layer** leaves it out.

These settings only write OCA metadata. Check how your importer uses them; OCA does not carry rigs, masks or effects.

<a id="apps"></a>

## Opening it in other apps

- **Krita**: install RxLaboratory's [OCA for Krita](https://rxlab.guide/oca-krita/) plug-in, then import `Character.oca`. This is the recommended route for animation in Krita.
- Other OCA readers: support for opacity, blend modes and SVG layers varies.

Native Krita (.kra) export is not available.
