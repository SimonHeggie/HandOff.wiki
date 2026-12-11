# SVG

SVG delivers Grease Pencil, curves and text as editable paths and live text, in folders that follow your Collections. An animation is one SVG holding every drawing.

<a id="when"></a>

## When to use it

- A designer will edit shapes in Inkscape, Illustrator or Affinity Designer.
- You want resolution-independent artwork for print, web or a game engine that reads SVG.
- You want a lightweight animation that plays in a web browser.

<a id="setup"></a>

## Set it up

![The HandOff panel with an SVG output expanded, showing File Format, Color Depth, Flatten Image, Still Frame, Rasterise Grease Pencil, Use Principled Colour for Text, Target App set to Inkscape, One SVG Per Frame, Root Group, Keep Single GP Layer Groups, Tag Compatibility, Use Groups and Save as Render.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/screens/panel-svg.png)

*An SVG output and its options.*

Add an output, set **File Format** to **.SVG**, and choose the app that will open it in **Target App**. Read [what you need for editable vectors](https://github.com/SimonHeggie/HandOff/wiki/Vectors-text-and-fonts#requirements) first.

<a id="options"></a>

### Options

| Control | Default | What it does |
| --- | --- | --- |
| **Rasterise Grease Pencil** | Off | Writes Grease Pencil and text as pixels instead of editable paths. |
| **Use Principled Colour for Text** | Off | Keeps text with a plain Principled material editable, using its Base Color. |
| **Target App** | Inkscape | The app that will open the file. Sets layer names and how blend modes SVG lacks are drawn. |
| **One SVG Per Frame** | Off | Writes one SVG per frame instead of one SVG holding every frame. |
| **Root Group** | Authored Collections | Authored Collections uses your folders as they are. Custom Root wraps everything in one named group. |
| **Keep Single GP Layer Groups** | Off | Keeps a group for a Grease Pencil object's only layer. |

<a id="target-app"></a>

## Target App and blend modes

SVG has 16 blend modes. A Blender mode outside them is drawn with the nearest one, and the original mode is stored in the file's `data-handoff` metadata, so nothing silently becomes Normal. **Target App** picks names and blends for the app that will open the file:

- **Inkscape** (default): layers use Inkscape's layer names. Add is drawn as Screen, the nearest mode Inkscape has.
- **Illustrator / Affinity**: element IDs follow your names, which these apps show as layer names. Add is drawn as Screen.
- **Web Browser**: Add is drawn as true additive light (`plus-lighter`). Editors do not support it.

| Blender blend | Drawn in SVG as |
| --- | --- |
| Add | Screen (Web Browser: true Add) |
| Subtract | Difference |
| Divide | Colour Dodge |
| Linear Light, Vivid Light, Pin Light | Hard Light |
| Linear Burn | Multiply |
| Multiply, Screen, Overlay, Darken, Lighten, Hard Light, Soft Light, Colour Dodge, Colour Burn, Difference, Exclusion, Hue, Saturation, Colour, Luminosity | The same mode |

Approximated blends are listed in the export notices. If the exact look matters more than editing, use Rasterise Grease Pencil for that output.

<a id="animation"></a>

## Animation in one SVG

![Diagram of an animated SVG's structure: Character, Body, then groups named Frames 0001-0004 (visible), Frames 0005-0008 (hidden) and Frames 0009-0012 (hidden, a clone of the first).](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/diagrams/svg-animation.png)

*The example scene's Body layer inside the animated SVG.*

Rendering an animation writes one SVG. Each layer holds a group per drawing, named after the frames it covers (`Frames 0001-0004`). Only the first is visible when the file opens. A drawing that comes back is a clone of its first appearance, so it is stored once.

- **Web browsers** play the file at the scene's frame rate.
- **Inkscape** does not play animation: show and hide the frame groups to step through it.
- Turn on **One SVG Per Frame** to get a separate layered SVG for every frame instead.

<a id="result"></a>

## What you get

```
Character.svg     one file; rendered fallbacks are embedded inside it
```

Folders follow your Collections, exactly as in PSD. Layer names and IDs keep your names; inert `data-` attributes record where each element came from. Live text needs its font installed where the SVG is opened: add a [FONTS](https://github.com/SimonHeggie/HandOff/wiki/Vectors-text-and-fonts#fonts) output.

![The assembled Hatshepsut character beside an isolated Grease Pencil glint rendered from Shine.svg in Inkscape.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/showcase/hatshepsut-shine-svg.webp)

*The Grease Pencil glint exports as SVG while the character’s rendered surfaces remain pixels. Inkscape rendered the isolated `Shine.svg` on the right. The same glint is available inside the layered PSD as an embedded Smart Object.*

<a id="apps"></a>

## Opening it in other apps

- **Inkscape**: layers, clones, blends (with Add as Screen) and PowerStroke pressure strokes.
- **Illustrator, Affinity Designer**: choose the Illustrator / Affinity target so layers show your names. Pressure strokes may appear as plain outlines.
- **Web browsers**: choose Web Browser for true Add and for playing animations.

Editors may drop HandOff's metadata when they save. Importing an edited SVG back into Blender is not automatic.
