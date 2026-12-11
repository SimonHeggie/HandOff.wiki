# Vectors, text and fonts

Grease Pencil, 2D curves and text can arrive as editable shapes and live text in SVG and PSD, not just pixels.

![A shine shape from a production export shown as an editable SVG outline and as a rendered preview.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/vector-raster.png)

*The same exported artwork as editable vector paths (left) and rendered from that SVG (right).*

<a id="requirements"></a>

## What you need for editable vectors

1. Use an **orthographic** camera.
2. Turn on **Film > Transparent**.
3. Connect the Render Layers **Image** output straight to the File Output node. Compositor effects in between can only be delivered as pixels.
4. Leave **Rasterise Grease Pencil** and **Flatten Image** off.

After rendering, open the SVG or PSD and select a shape to check that it is editable.

<a id="what-converts"></a>

## What becomes editable

- **Grease Pencil** strokes and fills become paths. Modifiers are applied, so you get the shape you see, not a live modifier stack.
- **2D curves** become paths.
- **Text** stays live text where the font and layout allow.

Anything else, and anything the writer cannot reproduce faithfully, arrives as rendered pixels in the same place. In PSD, artwork that cannot become a native shape is a rendered layer with its SVG source attached as a Smart Object, so you can still open the vector version. [The table below](#features) lists what each writer supports.

A file that opens without errors is not proof of an exact match. Compare important artwork with Blender's render.

<a id="gp-layers"></a>

## Grease Pencil objects and layers

A Grease Pencil object with several layers becomes a folder named after the object, with one entry per layer, each keeping its name, blend mode and opacity.

A Grease Pencil object with only one layer is written as the object itself, carrying that layer's blend and opacity. This avoids a folder for every object holding one layer called "Converted Layer", the name Blender gives converted drawings. The layer name is kept as metadata. Turn on **Keep Single GP Layer Groups** to get the folder back.

<a id="shared"></a>

## Shared drawings become clones

Objects that share the same Grease Pencil data can become linked clones in SVG. In Inkscape, select a clone and use **Edit > Clone > Select Original** to edit the source once for every copy. **Unlink Clone** makes one copy independent. Clones that need different styling or shapes are written as separate drawings.

<a id="when-pixels"></a>

## When to choose pixels

Turn on **Rasterise Grease Pencil** when matching Blender's render exactly matters more than editing: lighting, complex materials, masks, textures and some gradient types only exist in the render. Pressure-varying strokes use Inkscape's PowerStroke with a plain outline as a fallback, which other apps may show as the outline only.

<a id="features"></a>

## Feature support

"Yes" means the writer produces it. It does not promise every app opens it identically.

| Blender feature | SVG | PSD | Limits |
| --- | --- | --- | --- |
| Simple Bézier path | Yes | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| Open or closed paths | Yes | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| Fill and stroke on same geometry | Yes | Limited | Current PSD writer separates fill and stroke paints. A single native fill/stroke shape remains to implement and validate. |
| Compound fills and holes | Yes | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| Different internal contour styles | Yes | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| Solid fill | Yes | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| Linear gradient | Yes | Limited | Native descriptor subset prototype: RGB linear interpolation, axis-aligned linear/circular radial; automatic publishing gated pending editor validation. |
| Radial gradient | Yes | Limited | Native descriptor subset prototype: RGB linear interpolation, axis-aligned linear/circular radial; automatic publishing gated pending editor validation. |
| Angle gradient | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Reflected gradient | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Diamond gradient | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Multiple gradient stops | Yes | Limited | Native descriptor subset prototype: RGB linear interpolation, axis-aligned linear/circular radial; automatic publishing gated pending editor validation. |
| Gradient transparency | Yes | Limited | Native descriptor subset prototype: RGB linear interpolation, axis-aligned linear/circular radial; automatic publishing gated pending editor validation. |
| Gradient-filled stroke | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Gradient clipped to shape | Yes | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Gradient Overlay effect | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Multiple overlapping gradients | Limited | Limited | Support describes this exporter; format capability is not writer or target-editor validation. |
| Gradient transforms | Yes | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Repeating or reflecting gradients | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Gradient colour interpolation | Limited | Limited | Support describes this exporter; format capability is not writer or target-editor validation. |
| SVG mesh gradient | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Pattern fill | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Uniform stroke width | Yes | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| Variable-width stroke | Limited | Limited | PSD exports fitted editable outlines with preserved centrelines; no native editable width-profile claim. SVG PowerStroke requires a compatible Inkscape reader. |
| Per-point stroke opacity | Limited | Limited | Support describes this exporter; format capability is not writer or target-editor validation. |
| Per-point stroke colour | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Separate fill and stroke opacity | Yes | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| Vector clipping | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Soft alpha masking | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Nested masks | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Drop shadow | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Inner shadow | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Inner/outer glow | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Stroke effects | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Bevel and emboss | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Colour overlay | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Pattern overlay | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Complex SVG filters | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Inkscape Live Path Effects | Limited | Limited | Support describes this exporter; format capability is not writer or target-editor validation. |
| Simple linked SVG clones | Yes | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Complex linked SVG clones | Limited | not_implemented | Affine-compatible GP geometry and paint share references; unsupported per-instance changes remain independent vectors with source identity. |
| Independent duplicated shapes | Yes | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| External linked assets | not_implemented | Yes | Automatic relative SVG source links for unsupported native PSD content, with cached visible previews. Same records for all editors. Reader tests passed; application editing validation remains unverified. |
| Editable text | Limited | Limited | Support describes this exporter; format capability is not writer or target-editor validation. |
| Text along path | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Text with custom effects | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Text requiring unavailable fonts | Limited | Limited | Support describes this exporter; format capability is not writer or target-editor validation. |
| 2D Blender curves | Yes | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| Grease Pencil flat fills | Yes | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| Grease Pencil lighting | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Evaluated curve modifiers | Limited | Limited | Support describes this exporter; format capability is not writer or target-editor validation. |
| Linked GP object instances | Yes | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Raster image | Yes | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| Mixed vector/raster artwork | Yes | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| Multiply blend | Yes | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| Screen blend | Yes | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| Add / Linear Dodge | Limited | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| Other blend modes | Limited | Yes | Support describes this exporter; format capability is not writer or target-editor validation. |
| Animated transform | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Animated geometry | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Bones/IK/FK/weights | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Unsupported vector feature | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |

<a id="text"></a>

## Text

For predictable flat colour, give text an **Emission** material. If your text uses a plain **Principled** material, turn on **Use Principled Colour for Text** to keep it editable with its Base Color and Alpha (lighting is not applied). Render again with F12 after changing this.

The receiving app needs the same font installed for live text to look right. Send the fonts with a FONTS output, described next.

<a id="fonts"></a>

## Send the fonts: the FONTS output

A FONTS output collects the font files your Blender text uses, so live text in a PSD or SVG looks right on someone else's computer.

![The HandOff panel with a FONTS output, showing Find Missing Font Files and Font Search Folder.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/screens/panel-fonts.png)

*A FONTS output.*

1. Add an output and set **File Format** to **FONTS**.
2. If Blender cannot find a font file, leave **Find Missing Font Files** on and point **Font Search Folder** at the folder that has it.
3. Render. Send the font list and its folder along with your PSD or SVG.

A new FONTS output's **Directory** starts at your personal font folder (for example `~/.local/share/fonts` on Linux), which installs the fonts for you. Change it to your delivery folder when you want to send them.

| Control | Default | What it does |
| --- | --- | --- |
| **Find Missing Font Files** | On | Looks in Font Search Folder for fonts Blender cannot find. It never swaps in a different font. |
| **Font Search Folder** | System fonts | Where to look for missing fonts. Starts at your system font folder. |

<a id="fonts-result"></a>

### What you get

```
Character.fonts.json       the list: which fonts were found or missing
Character.fonts/
  YourFont-Regular.otf     the font files
```

The JSON file is a list, not a font. The folder holds the font files HandOff could find. Blender's built-in font is included too.

HandOff never substitutes a different font: a font it cannot find is listed as missing. Check each font's licence before sending its files to someone else.
