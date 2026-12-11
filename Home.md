# HandOff user manual

HandOff is a Blender add-on that turns one render into the files other artists and apps need: layered Photoshop documents, editable SVG, OCA animation projects for Krita, Blender projects, image sequences and font files.

![Simon Heggie’s painted Hatshepsut concept alongside the finished character with crossed gold sceptres and a striped blue and gold headdress.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/showcase/hatshepsut-concept-and-render.webp)

*Hatshepsut by Simon Heggie. The painted character concept is on the left and the layered production still, rendered from the exported PSD by PhotoCraft, is on the right.*

Simon built HandOff to spend less time separating layers, rebuilding folders and recreating timing after a render. The Hatshepsut examples follow one of his character studies from the [Blender Compositor](https://github.com/SimonHeggie/HandOff/wiki/How-HandOff-works#view-layers) into [layered PSD](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB#result), [SVG](https://github.com/SimonHeggie/HandOff/wiki/SVG#result), [OCA](https://github.com/SimonHeggie/HandOff/wiki/OCA#result) and [new Blender projects](https://github.com/SimonHeggie/HandOff/wiki/BLEND-projects#setups).

![Diagram: Blender View Layers feed Render Layers nodes, which connect to a File Output node. HandOff keeps the render and builds PSD, SVG, OCA, BLEND, image and font outputs from it.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/diagrams/pipeline.png)

*One render, several outputs. Every chapter in this manual builds on this picture.*

<a id="who"></a>

## Who it is for

Artists and technical artists who draw or build artwork in Blender and hand it to someone working in another app: a painter in Photoshop or Krita, an animator rigging in Spine, a designer in Inkscape or Illustrator, or an editor in Blender's Video Sequencer.

HandOff works from Blender's Compositor. Each layer you want in the delivered file is a View Layer, connected to a **File Output** node. HandOff adds a panel to that node where you choose the formats you want. When you render, it writes them all.

<a id="what-you-get"></a>

## What you get

| You want | Use | Chapter |
| --- | --- | --- |
| Layers and folders to paint over or animate in Photoshop | PSD or PSB | [PSD and PSB](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB) |
| Editable vector shapes and text in Inkscape, Illustrator or Affinity | SVG | [SVG](https://github.com/SimonHeggie/HandOff/wiki/SVG) |
| A layered animation for Krita or another OCA app | OCA | [OCA](https://github.com/SimonHeggie/HandOff/wiki/OCA) |
| A Blender project built from the artwork, for rigging or editing | BLEND | [BLEND projects](https://github.com/SimonHeggie/HandOff/wiki/BLEND-projects) |
| One image per layer, or a flat image | PNG, TIFF, JPEG, EXR | [PNG, TIFF, JPEG and EXR](https://github.com/SimonHeggie/HandOff/wiki/PNG-TIFF-JPEG-and-EXR) |
| The font files your text uses | FONTS | [Vectors, text and fonts](https://github.com/SimonHeggie/HandOff/wiki/Vectors-text-and-fonts#fonts) |

<a id="limits"></a>

## What it does not do

HandOff delivers artwork: layers, drawings, their timing and their position. It does not yet transfer Blender armatures, bone weights or object animation as a rig. In Spine or Krita you rig or animate the delivered artwork yourself.

HandOff is alpha software. Check delivered files in the app that will use them before you send them on.

<a id="contents"></a>

## Contents

### Getting started

| [Install HandOff](https://github.com/SimonHeggie/HandOff/wiki/Install-HandOff) | What you need, installing the ZIP and opening this manual from Blender. |
| --- | --- |
| [Your first export](https://github.com/SimonHeggie/HandOff/wiki/Your-first-export) | A small scene from View Layers to a layered PSD, step by step. |

### Setting up your scene

| [How HandOff works](https://github.com/SimonHeggie/HandOff/wiki/How-HandOff-works) | View Layers, the File Output node, outputs and checking before you render. |
| --- | --- |
| [Layers, folders and order](https://github.com/SimonHeggie/HandOff/wiki/Layers-folders-and-order) | How Collections become folders and how layer order is kept. |
| [Naming tags](https://github.com/SimonHeggie/HandOff/wiki/Naming-tags) | Tags that merge, ungroup, hide or blend, and names for Spine, Generator and Krita. |
| [Blend modes](https://github.com/SimonHeggie/HandOff/wiki/Blend-modes) | Where blends come from, how far they reach, and what each format supports. |
| [Vectors, text and fonts](https://github.com/SimonHeggie/HandOff/wiki/Vectors-text-and-fonts) | Editable Grease Pencil, curves and text, and sending the fonts with them. |

### Rendering and animation

| [Animation and frame reuse](https://github.com/SimonHeggie/HandOff/wiki/Animation-and-frame-reuse) | Exporting a frame range, reused drawings, trimming and file names. |
| --- | --- |
| [Re-Export and the cache](https://github.com/SimonHeggie/HandOff/wiki/Re-Export-and-the-cache) | Rebuilding files without rendering again, and managing saved renders. |

### Output formats

| [PSD and PSB](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB) | Layered Photoshop documents, Smart Objects and the Video Timeline. |
| --- | --- |
| [SVG](https://github.com/SimonHeggie/HandOff/wiki/SVG) | Editable vector files for Inkscape, Illustrator, Affinity and browsers. |
| [OCA](https://github.com/SimonHeggie/HandOff/wiki/OCA) | Layered animation projects for Krita and other OCA apps. |
| [BLEND projects](https://github.com/SimonHeggie/HandOff/wiki/BLEND-projects) | Blender projects rebuilt from the artwork, in four setups. |
| [PNG, TIFF, JPEG and EXR](https://github.com/SimonHeggie/HandOff/wiki/PNG-TIFF-JPEG-and-EXR) | One image per layer, or a flat image, with clean file names. |

### Quick lookup

| [Troubleshooting](https://github.com/SimonHeggie/HandOff/wiki/Troubleshooting) | Common problems, known issues and how to report a problem. |
| --- | --- |
| [All controls](https://github.com/SimonHeggie/HandOff/wiki/All-controls) | Every control in one place, with where to find it and its default. |
| [Glossary](https://github.com/SimonHeggie/HandOff/wiki/Glossary) | The terms this manual uses. |
| [Sources and credits](https://github.com/SimonHeggie/HandOff/wiki/Sources-and-credits) | Where the facts in this manual come from. |

New to HandOff? Read [Install](https://github.com/SimonHeggie/HandOff/wiki/Install-HandOff), then follow [Your first export](https://github.com/SimonHeggie/HandOff/wiki/Your-first-export). The chapters in Setting up your scene explain the rules behind everything else, and each output format chapter covers that format's own options. Quick lookup has every control, the glossary and troubleshooting.

## Download

[HandOff releases](https://github.com/SimonHeggie/HandOff/releases). Install the release ZIP; GitHub's source download does not include the add-on's dependencies.

**Development**

- [Performance and limitations](https://github.com/SimonHeggie/HandOff/blob/main/docs/PERFORMANCE.md)
- [Roadmap](https://github.com/SimonHeggie/HandOff/blob/main/docs/ROADMAP.md)
