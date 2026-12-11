# Vector artwork (.SVG)

<a id="vectors"></a>

## Keep supported artwork editable

1. Use an **orthographic camera** and enable **Film Transparent**.
2. Connect the relevant Render Layers Image output to the File Output node. Compositor processing can require rendered pixels.
3. Add **.SVG**. Leave **Rasterise Grease Pencil** and Flatten Image off for editable content.
4. Render, open the SVG, and inspect a path or text object in your editor.

**Expected result:** supported GP strokes, 2D Curves and Text remain editable. Incompatible content uses raster fallback where supported. A successfully written SVG is not proof of an exact visual match.

![Actual Hatshepsut shine artwork shown as an editable SVG source and a PNG preview rendered from that SVG.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/vector-raster.png)

*The same exported shine asset, shown as vector source and a raster preview. This PNG was rendered from the SVG; it is not evidence of an exact match to Blender’s render.*

<a id="vector-camera"></a>

## When to use rendered pixels

Choose **Rasterise Grease Pencil** when the exact Blender render matters more than editable paths. Lighting, complex materials, masks and compositor effects may need pixels. Compare gradients, transparency and blends in the receiving editor.

<a id="vector-instances"></a>

## Edit shared artwork once

Supported Blender objects sharing a GP datablock can become linked SVG clones. In Inkscape, use **Edit > Clone > Select Original**, then edit the shared source. **Unlink Clone** makes one copy independent. Incompatible geometry, styling or transforms can require separate vectors instead.

<a id="vector-text"></a>

## Keep text editable

Use a constant Emission material for predictable flat colour. **Use Principled Colour for Editable Text** keeps eligible Principled text editable with a flat fill from its constant Base Color and Alpha, without lighting. Textures, unsupported layouts and other effects may require rendered pixels. Render with F12 after changing this setting. Deliver required fonts using [FONTS](https://github.com/SimonHeggie/HandOff/wiki/Font-delivery).

<a id="svg-target"></a>

## Target App and blend modes

SVG has 16 blend modes. A Blender blend outside them is drawn with the nearest one, and the authored mode is kept in the file's `data-handoff` metadata. Nothing is silently drawn as Normal. Choose the application that will open the file with **Target App**:

- **Inkscape** (default): Inkscape layer names. Add is drawn as Screen, the nearest mode Inkscape has.
- **Illustrator / Affinity**: element IDs follow your authored names, which these applications show as layer names. Add is drawn as Screen.
- **Web Browser**: Add is drawn as a true additive blend (`plus-lighter`). Editors do not support it.

| Blender blend | SVG blend |
| --- | --- |
| Add | Screen (Web Browser: true Add) |
| Subtract | Difference |
| Divide | Colour Dodge |
| Linear Light, Vivid Light, Pin Light | Hard Light |
| Linear Burn | Multiply |
| Multiply, Screen, Overlay, Darken, Lighten, Hard Light, Soft Light, Colour Dodge, Colour Burn, Difference, Exclusion, Hue, Saturation, Colour, Luminosity | The same mode |

A Grease Pencil layer's blend reaches everything drawn before it in the same View Layer, including other Grease Pencil objects, as it does in Blender. The View Layer is where the blend stops: its group is isolated, so a blend never reaches the View Layers below.

<a id="svg-layer-groups"></a>

## One-layer Grease Pencil objects

A Grease Pencil object with one drawing layer is written as the object itself. Its paths are named after the object, and the layer's blend and opacity move onto the object. The layer name, often Blender's "Converted Layer", is kept as metadata only. Objects with several layers keep a group per layer with its authored name. Enable **Keep Single GP Layer Groups** (SVG, PSD and OCA) to keep a group for every layer.

<a id="svg-animation"></a>

## Animation in one SVG

When you render an animation to SVG, HandOff writes one layered file. Each layer holds a group per drawing, named `Frame 0001` or `Frames 0001-0004` for a held drawing. Only the first frame is visible; show and hide the frame groups to step through the animation in Inkscape. A drawing that returns later is a clone of its first appearance, not a second copy, which keeps the file small. Web browsers play the file at the scene frame rate. Inkscape does not play animation. Enable **One SVG Per Frame** to write a separate layered SVG for each frame instead.

<a id="psd-vector-source"></a>

## When the destination is PSD/PSB

The writer tries supported native shapes, gradients and text before fallback. For incompatible artwork it can keep rendered pixels with an editable SVG Smart Object, embedded in the PSD by default. The embedded SVG uses your authored names as element IDs, which Photoshop-family editors show as layer names. See [PSD and PSB](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB-colour) for Save SVG Files and Link Vector Files.

<a id="vector-modifiers"></a>

<details>
<summary>Modifiers, pressure strokes and GP layer blends</summary>

Supported modifiers produce editable evaluated paths, not a live Blender modifier stack. Supported varying-width strokes can use Inkscape PowerStroke plus a portable outline. Other readers may show the outline only. Complex pressure, opacity, brush or lighting combinations can require raster fallback.

Blend modes drawn with a nearest SVG mode, and nonlinear colour transforms, can differ between Blender and SVG readers. Approximations are listed in the conversion log. Use the rendered representation when the difference matters.

</details>

<a id="source-identity"></a>

<details>
<summary>SVG names, source IDs and scripting fields</summary>

Visible labels keep authored names. Unique element IDs and inert `data-asset-*` attributes retain source identity where possible. Third-party editors may remove metadata, and automatic round-trip importing is not implemented. SVG event fields such as onclick are scripting hooks; HandOff does not fill them with action scripts.

</details>

<a id="conversion-policy"></a>

<details>
<summary>Detailed writer capability reference</summary>

**Written** describes implementation, not universal visual equivalence or validated editing in every application. **Limited** requires the feature-specific conditions below. Format support and reader validation remain separate facts in the shared `compatibility/vector_features.csv` registry. Do not treat the preferred representation as an automatic conversion guarantee.

| Source feature | SVG writer | PSD/PSB writer | Limits |
| --- | --- | --- | --- |
| Simple Bézier path | Written | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
| Open or closed paths | Written | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
| Fill and stroke on same geometry | Written | Limited | Current PSD writer separates fill and stroke paints. A single native fill/stroke shape remains to implement and validate. |
| Compound fills and holes | Written | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
| Different internal contour styles | Written | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
| Solid fill | Written | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
| Linear gradient | Written | Limited | Native descriptor subset prototype: RGB linear interpolation, axis-aligned linear/circular radial; automatic publishing gated pending editor validation. |
| Radial gradient | Written | Limited | Native descriptor subset prototype: RGB linear interpolation, axis-aligned linear/circular radial; automatic publishing gated pending editor validation. |
| Angle gradient | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Reflected gradient | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Diamond gradient | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Multiple gradient stops | Written | Limited | Native descriptor subset prototype: RGB linear interpolation, axis-aligned linear/circular radial; automatic publishing gated pending editor validation. |
| Gradient transparency | Written | Limited | Native descriptor subset prototype: RGB linear interpolation, axis-aligned linear/circular radial; automatic publishing gated pending editor validation. |
| Gradient-filled stroke | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Gradient clipped to shape | Written | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Gradient Overlay effect | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Multiple overlapping gradients | Limited | Limited | Support describes this exporter; format capability is not writer or target-editor validation. |
| Gradient transforms | Written | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Repeating or reflecting gradients | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Gradient colour interpolation | Limited | Limited | Support describes this exporter; format capability is not writer or target-editor validation. |
| SVG mesh gradient | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Pattern fill | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Uniform stroke width | Written | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
| Variable-width stroke | Limited | Limited | PSD exports fitted editable outlines with preserved centrelines; no native editable width-profile claim. SVG PowerStroke requires a compatible Inkscape reader. |
| Per-point stroke opacity | Limited | Limited | Support describes this exporter; format capability is not writer or target-editor validation. |
| Per-point stroke colour | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Separate fill and stroke opacity | Written | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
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
| Simple linked SVG clones | Written | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Complex linked SVG clones | Limited | not_implemented | Affine-compatible GP geometry and paint share references; unsupported per-instance changes remain independent vectors with source identity. |
| Independent duplicated shapes | Written | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
| External linked assets | not_implemented | Written | Automatic relative SVG source links for unsupported native PSD content, with cached visible previews. Same records for all editors. Reader tests passed; application editing validation remains unverified. |
| Editable text | Limited | Limited | Support describes this exporter; format capability is not writer or target-editor validation. |
| Text along path | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Text with custom effects | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Text requiring unavailable fonts | Limited | Limited | Support describes this exporter; format capability is not writer or target-editor validation. |
| 2D Blender curves | Written | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
| Grease Pencil flat fills | Written | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
| Grease Pencil lighting | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Evaluated curve modifiers | Limited | Limited | Support describes this exporter; format capability is not writer or target-editor validation. |
| Linked GP object instances | Written | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Raster image | Written | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
| Mixed vector/raster artwork | Written | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
| Multiply blend | Written | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
| Screen blend | Written | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
| Add / Linear Dodge | Limited | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
| Other blend modes | Limited | Written | Support describes this exporter; format capability is not writer or target-editor validation. |
| Animated transform | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Animated geometry | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Bones/IK/FK/weights | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |
| Unsupported vector feature | not_implemented | not_implemented | Support describes this exporter; format capability is not writer or target-editor validation. |

</details>
