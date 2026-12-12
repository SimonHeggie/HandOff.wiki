PSD gives a painter or animator your layers, folders, blend modes and colour labels, with editable vectors and text where possible. Animations become a Photoshop Video Timeline.

<a id="when"></a>

## When to use it

- Someone will paint over, adjust or recolour the artwork in Photoshop, Photopea or another PSD editor.
- You need a layered still, or a timeline animation for Photoshop.
- For an animation in Krita, use [OCA](https://github.com/SimonHeggie/HandOff/wiki/OCA) instead: Krita does not read PSD timelines.

Choose **.PSD** normally. HandOff switches to PSB on its own when the document is too large for PSD. Choose **.PSB** to always write PSB.

<a id="setup"></a>

## Set it up

![The HandOff panel with a PSD output expanded, showing Directory, Custom Name, File Format, Color Depth, Flatten Image, Still Frame, Fixed Crop Across Frames, PSD Compression, Rasterise Grease Pencil, Use Principled Colour for Text, Link Vector Files, Save SVG Files, Assets Folder, Keep Single GP Layer Groups, Tag Compatibility, Use Groups and Save as Render.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/screens/panel-psd.png)

*A PSD output and its options.*

Click **Add Format Output**, set **File Format** to **.PSD** and choose a **Directory**. Render with F12 for a layered still or Ctrl+F12 for a timeline.

<a id="options"></a>

### Options

| Control | Default | What it does |
| --- | --- | --- |
| **Fixed Crop Across Frames** | Off | Gives every drawing of a layer the same crop. Shown when Trim whitespace is on. |
| **PSD Compression** | Automatic | How pixel data is compressed. Automatic suits all tested apps. |
| **Rasterise Grease Pencil** | Off | Writes Grease Pencil and text as pixels instead of editable vectors. |
| **Use Principled Colour for Text** | Off | Keeps text with a plain Principled material editable, using its Base Color. |
| **Link Vector Files** | Off | Smart Objects link to SVG files next to the PSD instead of storing them inside it. |
| **Save SVG Files** | Off | Also saves each embedded SVG as a separate file. |
| **Assets Folder** | Empty | Folder for saved or linked SVG files. Empty uses <document name>.assets. |
| **Keep Single GP Layer Groups** | Off | Keeps a folder for a Grease Pencil object's only layer (often named "Converted Layer"). |

The options every output shares are in [All controls](https://github.com/SimonHeggie/HandOff/wiki/All-controls#output).

<a id="result"></a>

## What you get

![The exported PSD with separate forearm and sceptre folders, colour labels, and the Shine group set to Overlay in the Layers panel.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/screens/psd-layers.webp)

*Open the PSD and check the Layers panel for the exported folders, colour labels and blend modes. Expand a folder to inspect its layers.*

A still from the example scene is shown in [Your first export](https://github.com/SimonHeggie/HandOff/wiki/Your-first-export#result). An animation (Ctrl+F12) of the same scene gives:

```
Character.psd
  FX-Glow / Glow                       folder, Linear Dodge (Add)
    Glow                               Smart Object, held for all 12 frames
  Character
    Head
      Head                             Video Group
        Head_00000                     Smart Object, frames 1-4
        Head_00001                     Smart Object, frames 5-8
        Head_00002                     Smart Object, frames 9-12, shares Head_00000's source
    Body
      Body                             Video Group, clips as for Head
  FX-Shadow / Shadow                   folder, Multiply
    Shadow                             Smart Object, held for all 12 frames
  Background / Background              Smart Object, held for all 12 frames
```

<a id="timeline"></a>

## Animation: the Video Timeline

Each animated layer becomes a Video Group named after the layer, holding one clip per exposure. Clips are numbered from zero (`Head_00000`, `Head_00001`). Every clip in a Video Group is a Smart Object, so all drawings of a layer are edited the same way: double-click a clip to open its drawing. A drawing that comes back is a new clip that shares the earlier clip's source, so editing it once changes both. A layer that never changes is one layer held for the whole animation.

![A three-frame Hatshepsut animation in Photopea. The Timeline has one track per layer with three numbered clips each, and Shine as one clip held across the animation. The Layers panel shows matching Video Groups.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/screens/psd-timeline.webp)

*A three-frame animation from the Hatshepsut project in Photopea. Each animated layer is a Video Group with one clip per drawing, shown as its own track in the Timeline. Shine never changes, so it is one clip held for the whole animation.*

The timeline starts at the first exported frame, and its length, work area and frame rate follow your render. Zoom, ruler units and canvas framing are up to the receiving app.

Photoshop plays several drawings on one track only from a Video Group, so animated layers keep their Video Group even with **Use Groups** off. The panel reminds you of this.

<a id="vectors"></a>

## Editable vectors and SVG sources

Where it can, HandOff writes Grease Pencil, curves and text as native PSD shapes and text. Artwork that cannot be a native shape is delivered as rendered pixels with its SVG source attached as a Smart Object, so you can open and edit the vector version. The SVG uses your authored names, which Photoshop-family editors show as layer names.

![Diagram: by default Character.psd contains every SVG source. With Link Vector Files on, the PSD sits next to a Character.assets folder whose subfolders follow the Collections, for example FX/Glow/Glow.svg.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/diagrams/psd-vectors.png)

*Embedded (default) and linked SVG sources.*

- **Embedded** (default): every SVG source is inside the PSD. Send the PSD on its own.
- **Save SVG Files**: also writes each SVG to the **Assets Folder**, for example to edit them in Inkscape.
- **Link Vector Files**: the Smart Objects point to SVG files in the Assets Folder instead of containing them. Keep that folder next to the PSD. Subfolders follow your Collections, with tags removed and `.ungroup` Collections skipped, for example `Character.assets/FX/Glow/Glow.svg`.

An SVG that cannot be embedded is always saved to the Assets Folder, and the export notices say so.

**Linked Smart Objects have not been tested in Photoshop.** They use Photoshop's own link record. PhotoCraft shows the stored preview but does not open the linked file. Use the embedded default unless you need linking.

<a id="colour"></a>

## Colour and bit depth

- **8-bit and 16-bit** PSDs store display colours, as you see them with your scene's view transform, with an embedded colour profile (sRGB unless the render had its own).
- **32-bit** stores scene-linear values for layered stills. It is experimental: check the file opens correctly in your app. Timelines use 8 or 16-bit.
- With a custom OCIO configuration, HandOff cannot know the right profile, so it leaves the profile out and says so.

<a id="apps"></a>

## Opening it in other apps

| App | Result |
| --- | --- |
| Photopea | Tested with a three-frame timeline: layers, drawings and timing play correctly. |
| Photoshop | Not yet tested directly. The file follows Photoshop's format; please report problems. |
| Krita | Layers and folders open. Krita does not read the timeline, so all drawings of an animated layer show at once. Use OCA for Krita animation, or a Still Frame PSD. |
| PhotoCraft | As Krita: layers open, the timeline does not. Linked Smart Objects show their preview only. |

Krita's notes: [Krita PSD documentation](https://docs.krita.org/en/general_concepts/file_formats/file_psd.html). PhotoCraft: [timeline import issue](https://github.com/storytold/photocraft/issues/4114).
