# Naming tags

Add a short tag to the end of a Collection or View Layer name to change how it is delivered. Tags never appear in the delivered names.

![Diagram of the .merge, .ungroup, .ignore and .ref tags, each shown as a Blender Collection before and the delivered result after.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/diagrams/tags.png)

*The four folder tags, before and after export.*

<a id="folder-tags"></a>

## Tags for Collections and layers

| Tag | Put it on | Effect |
| --- | --- | --- |
| `.merge` | Collection | Everything in the Collection becomes one painted layer, named after the Collection. The layers are combined in their stack order. |
| `.ungroup` | Collection | No folder for this Collection. Its contents move up into the folder above. |
| `.ignore` | Collection or View Layer | Left out of every output, along with everything inside it. |
| `.ref` | Collection or View Layer | Delivered as a hidden reference: hidden in PSD, marked as reference in OCA. Use it for roughs and guides. `.reference` works too. |

Examples: a Collection called `Hair.merge` is delivered as one layer named Hair. A View Layer called `Sketch.ignore` is not delivered at all.

You cannot use `.merge` and `.ungroup` on the same Collection; the export stops with an error saying so.

<a id="blend-tags"></a>

## Blend tags for layers

End a View Layer (or File Output input) name with a blend mode to set that layer's blend mode in the delivered file:

| Tag | Blend mode |
| --- | --- |
| `.normal` | Normal |
| `.multiply` | Multiply |
| `.screen` | Screen |
| `.add` (also `.additive`, `.linear_dodge`) | Add, called Linear Dodge (Add) in Photoshop |
| `.overlay` | Overlay |
| `.darken` | Darken |
| `.lighten` | Lighten |

A double underscore works too: `Shadow__multiply` is the same as `Shadow.multiply`. Blend tags go on layers, not Collections. To blend a whole folder, see [Blend modes](https://github.com/SimonHeggie/HandOff/wiki/Blend-modes#folders).

In Hatshepsut’s scene, `Eyes_Shade.multiply` shadows the eyes, `Eyes_Reflect.add` raises the highlights and `Shine.overlay` controls the glint. The [PSD example](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB#result) shows the layer names with the tags removed and the blend modes applied.

<a id="merge-details"></a>

## How .merge combines layers

HandOff combines the saved pixels of the merged layers, top to bottom, using their blend modes. If every layer in the merge uses Multiply, or every one uses Add, or every one uses Screen, the merged layer keeps that mode and the picture does not change. Otherwise the merged layer is Normal, which can look different where a layer's blend depended on artwork outside the folder; the export notices say when this happens. Check merges with mixed blend modes in the receiving app.

If a Collection's layers are split by other layers in between (see [Why a folder can appear twice](https://github.com/SimonHeggie/HandOff/wiki/Layers-folders-and-order#split-folders)), each run is merged separately and named `Hair-A`, `Hair-B` and so on.

<a id="other-apps"></a>

## Names for Spine, Generator and Krita

Spine, Photoshop Generator and Krita's OCA exporter read instructions from layer names, such as Spine's `[slot:name]`. Choose one in an output's **Tag Compatibility** and HandOff rewrites your tags into that app's form in the delivered file.

- **No Conversion** (default) delivers names as you wrote them, minus HandOff's own tags.
- **Spine**, **Photoshop Generator** or **OCA / Krita** converts every tag in the table below that has an equivalent. Your Blender names never change.
- A tag with no equivalent is left as written, and Check Export Status lists it.
- Flattened outputs have no layer names, so Tag Compatibility is locked for them.

You can also write an app's own syntax straight into a Blender name, for example Spine's `[slot:arm]` or Generator's `Icon.png8`; HandOff leaves it alone with No Conversion. HandOff does not export a Spine skeleton or run Photoshop Generator; it only names layers the way those tools expect.

<a id="matrix"></a>

### Tag table

"none" means the app has no equivalent. Click a function for details.

| Function | In Blender | Spine | Generator | Krita (OCA) |
| --- | --- | --- | --- | --- |
| [Ignore / omit on export](#tag-exclude) | `.ignore` | `[ignore]` | none | `_ignore_` |
| [Reference / guide artwork](#tag-reference) | `.ref` | `[ignore]` | none | `_reference_` |
| [Merge a group into one paint layer](#tag-merge) | `.merge` | `[merge]` | none | `_merge_` |
| [Preserve layer hierarchy](#tag-group) | `.ungroup` | none | none | none |
| [Hidden / initial visibility](#tag-hidden) | `.hidden` | none | none | none |
| [Layer / group blend mode](#tag-blend) | `.normal` | none | none | none |
| [Asset image subfolder](#tag-folder) | `.folder` | `[folder]` | `icons/Icon.png` | none |
| [Generate named asset / file format](#tag-asset-format) | none | none | `Icon.png` | none |
| [Multiple assets from a single layer](#tag-asset-multiple) | none | none | `Icon.png,Icon.jpg` | none |
| [Generated asset relative scale](#tag-asset-scale) | none | none | `200% Logo.png` | none |
| [Absolute asset dimensions](#tag-asset-dimensions) | none | none | `100x100 Icon.png` | none |
| [JPEG quality](#tag-asset-quality) | none | none | `Hero.jpg80%` | none |
| [PNG variant](#tag-asset-depth) | none | none | `Icon.png24` | none |
| [Slot assignment](#tag-slot) | `.slot:name` | `[slot]` | none | none |
| [Bone assignment](#tag-bone) | `.bone:name` | `[bone]` | none | none |
| [Skin / placeholder assignment](#tag-skin) | `.skin:name` | `[skin]` | none | none |
| [Mesh attachment](#tag-mesh) | `.mesh:name` | `[mesh]` | none | none |
| [Spine attachment image path](#tag-attachment-path) | none | `[path:name]` | none | none |
| [Trim whitespace / canvas / mask](#tag-trim) | none | `[trim]` | none | none |
| [Attachment padding](#tag-padding) | none | `[pad:number]` | none | none |
| [Attachment inverse rotation](#tag-rotation) | none | `[rotate:degrees]` | none | none |
| [Spine origin marker](#tag-origin) | none | `[origin]` | none | none |
| [Spine overlay mask](#tag-overlay) | none | `[overlay]` | none | none |
| [Create bones for group immediate children](#tag-child-bones) | none | `[bones]` | none | none |
| [Create slots for group immediate children](#tag-child-slots) | none | `[slots]` | none | none |
| [Pattern rename for name, path, bone and slot](#tag-group-pattern) | none | `[name:prefix*suffix]` | none | none |

<a id="generator-syntax"></a>

### Photoshop Generator file names

Generator reads a layer name as a file name with options. Examples Generator accepts:

| Purpose | Example |
| --- | --- |
| JPEG quality | `Photo.jpg80%` |
| PNG depth | `Icon.png8`, `Icon.png24`, `Icon.png32` |
| Scale | `200% Logo.png` |
| Size | `100x80 Thumb.png`, `100x? Logo.png` |
| Several files | `Icon.png8, Icon.jpg90%` |
| Subfolder | `icons/Icon.png` |

Not accepted: `100x100foo.png` (no space), `80x100 60% foo.png` (two kinds of scaling), colons or asterisks.

<a id="details"></a>

## Each tag function in detail

<a id="tag-exclude"></a>

### Ignore / omit on export

Do not include a layer or group in the target export.

In Blender: `.ignore`

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[ignore]` | Spine import ignores target and descendants. |
| Photoshop Generator | none | Generator has no standalone ignore directive. An ordinary layer name without asset filename will not itself trigger an asset. |
| Krita (OCA) | `_ignore_` | Krita exporter excludes the layer; native OCA writer omits it. |

**Note:** Spine [ignore] can preserve a visible PSD reference, whereas excluding a layer from the PSD removes it completely.

<a id="tag-reference"></a>

### Reference / guide artwork

Keep for the artist but mark non-rendering/non-exporting downstream.

In Blender: `.ref`

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[ignore]` | Spine has no reference tag; [ignore] stops importer from creating an attachment. |
| Photoshop Generator | none | No Generator reference directive; keep a normal hidden layer without a Generator filename. |
| Krita (OCA) | `_reference_` | Krita OCA exporter marks a reference; native OCA layer.reference=true. |

**Note:** Reference artwork can remain available as a guide. Spine [ignore] omits it on import, while OCA marks it as reference content.

<a id="tag-merge"></a>

### Merge a group into one paint layer

HandOff rasterizes a tagged Blender Collection into one PSD/OCA pixel layer. Its name comes from the group, with .merge removed. Multiple child render layers are composited in their stack order.

In Blender: `.merge`

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[merge]` | Spine [merge] asks its importer to flatten an existing PSD group. HandOff .merge is applied during PSD creation, resulting in one paint layer. |
| Photoshop Generator | none | Generator flattens a group only into a generated asset file; it does not change the PSD layer hierarchy. |
| Krita (OCA) | `_merge_` | Krita OCA export can flatten tagged groups. HandOff writes already merged pixels in native OCA. |

**Note:** HandOff merges cached pixels without changing Blender geometry. Mixed group blend modes can look different after flattening when they depend on backdrop artwork outside the group. Test complex compositing before delivery.

<a id="tag-group"></a>

### Preserve layer hierarchy

Keep authored parent/child grouping.

In Blender: `.ungroup`

| App | Written as | Notes |
| --- | --- | --- |
| Spine | none | Spine [folder] controls the attachment output directory. PSD groups retain their own hierarchy. |
| Photoshop Generator | none | Generator can use any group for compositing but does not use arbitrary folder names as paths. |
| Krita (OCA) | none | Native OCA expresses groups structurally; no naming tag required. |

**Note:** Group membership must preserve original draw order; noncontiguous hierarchy needs split group instances.

<a id="tag-hidden"></a>

### Hidden / initial visibility

Preserve artwork but open it hidden.

In Blender: `.hidden`

| App | Written as | Notes |
| --- | --- | --- |
| Spine | none | Spine can optionally ignore hidden layers on import. |
| Photoshop Generator | none | Photoshop Generator follows the normal layer visibility settings when producing assets. |
| Krita (OCA) | none | No OCA name tag needed. |

<a id="tag-blend"></a>

### Layer / group blend mode

Preserve blending behaviour where known to be compatible.

In Blender: `.normal`

| App | Written as | Notes |
| --- | --- | --- |
| Spine | none | Spine only recognises these four imported modes. |
| Photoshop Generator | none | No name tag; asset generation renders composite. |
| Krita (OCA) | none | See canonical blending table; OCA uses Krita semantics. |

**Note:** Unrecognised modes produce warnings. Check the appearance of nested blend groups after export.

<a id="tag-folder"></a>

### Asset image subfolder

Place extracted image assets within a directory structure.

In Blender: `.folder`

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[folder]` | Spine attachment output paths and hierarchy. |
| Photoshop Generator | `icons/Icon.png` | Generator creates subfolder paths only as part of an asset filename. |
| Krita (OCA) | none | Folder structure from group and layer metadata; not a name directive. |

**Note:** Grouping folders can organise artwork without creating an asset output directory.

<a id="tag-asset-format"></a>

### Generate named asset / file format

Generate one asset file with an explicit image format.

| App | Written as | Notes |
| --- | --- | --- |
| Spine | none | No direct equivalent; preserve original expression and warn. |
| Photoshop Generator | `Icon.png` | These names activate Generator when enabled and PSD saved. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

**Note:** SVG generation from raster content does not create genuinely editable vector artwork.

<a id="tag-asset-multiple"></a>

### Multiple assets from a single layer

Export alternative formats/sizes from one layer.

| App | Written as | Notes |
| --- | --- | --- |
| Spine | none | No direct equivalent; preserve original expression and warn. |
| Photoshop Generator | `Icon.png,Icon.jpg` | Comma and plus both separate asset specifications. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-asset-scale"></a>

### Generated asset relative scale

Resize output asset while leaving PSD source pixels unchanged.

| App | Written as | Notes |
| --- | --- | --- |
| Spine | none | Spine inverse attachment scale controls the attachment transform. Generator asset sizing is set through filenames. |
| Photoshop Generator | `200% Logo.png` | Percentage prefix followed by space. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-asset-dimensions"></a>

### Absolute asset dimensions

Set generated asset width, height or proportional wildcard dimensions.

| App | Written as | Notes |
| --- | --- | --- |
| Spine | none | No direct equivalent; preserve original expression and warn. |
| Photoshop Generator | `100x100 Icon.png` | Units px/in/cm/mm; cannot combine absolute and percentage size. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-asset-quality"></a>

### JPEG quality

Encode JPEG output quality in a generated filename.

| App | Written as | Notes |
| --- | --- | --- |
| Spine | none | No direct equivalent; preserve original expression and warn. |
| Photoshop Generator | `Hero.jpg80%` | JPEG 1-10 or 1%-100%; no suffix defaults to 90%. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-asset-depth"></a>

### PNG variant

Select PNG-8 indexed, PNG-24 RGB or PNG-32 RGBA Generator asset.

| App | Written as | Notes |
| --- | --- | --- |
| Spine | none | No direct equivalent; preserve original expression and warn. |
| Photoshop Generator | `Icon.png24` | Default png32. These options control PNG channel variants and do not specify per-channel bit depth. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

**Note:** Never translate png32 to 32-bit-float; Generator png32 is 32 total bits (8 RGBA).

<a id="tag-slot"></a>

### Slot assignment

Assign attachments to named Spine slots.

In Blender: `.slot:name`

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[slot]` | Closest ancestor slot applies. |
| Photoshop Generator | none | No direct equivalent; preserve original expression and warn. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-bone"></a>

### Bone assignment

Create or assign Spine bones.

In Blender: `.bone:name`

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[bone]` | Bone positioned using first visible layer center. |
| Photoshop Generator | none | No direct equivalent; preserve original expression and warn. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-skin"></a>

### Skin / placeholder assignment

Create Spine skin placeholders.

In Blender: `.skin:name`

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[skin]` | Closest skin defines skin name; ancestor tags affect folders. |
| Photoshop Generator | none | No direct equivalent; preserve original expression and warn. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-mesh"></a>

### Mesh attachment

Create/link mesh attachment in Spine.

In Blender: `.mesh:name`

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[mesh]` | Documentation restricts these to layers or merged groups. |
| Photoshop Generator | none | No direct equivalent; preserve original expression and warn. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-attachment-path"></a>

### Spine attachment image path

Override attachment image path independently from layer name.

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[path:name]` | Slash at start makes path absolute relative to image root; different from Generator asset path. |
| Photoshop Generator | none | Generator paths are full output filename specifications, with file extensions. |
| Krita (OCA) | none | OCA stores the frame image path in metadata. |

<a id="tag-trim"></a>

### Trim whitespace / canvas / mask

Control trimming of exported attachments.

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[trim]` | Spine switches whitespace removal, canvas size, or mask trim. |
| Photoshop Generator | none | No direct equivalent; preserve original expression and warn. |
| Krita (OCA) | none | No standard direct trim flag; preprocessing would be required. |

<a id="tag-padding"></a>

### Attachment padding

Add padding pixels for imported attachment.

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[pad:number]` | Spine PSD importer-specific padding. |
| Photoshop Generator | none | No direct equivalent; preserve original expression and warn. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-rotation"></a>

### Attachment inverse rotation

Rotate extracted attachment inversely for atlas use.

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[rotate:degrees]` | Spine attachment inverse rotation. |
| Photoshop Generator | none | No direct equivalent; preserve original expression and warn. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-origin"></a>

### Spine origin marker

Use layer center as origin and do not export marker image.

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[origin]` | Spine layer origin marker; guides are another way to set origin. |
| Photoshop Generator | none | No direct equivalent; preserve original expression and warn. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-overlay"></a>

### Spine overlay mask

Clipping-like overlay for underlying layers.

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[overlay]` | Spine overlay behavior; not a general PSD clipping mask. |
| Photoshop Generator | none | No direct equivalent; preserve original expression and warn. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-child-bones"></a>

### Create bones for group immediate children

Automatically add bone tags to immediate children.

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[bones]` | Group auto-tag and suppression. |
| Photoshop Generator | none | No direct equivalent; preserve original expression and warn. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-child-slots"></a>

### Create slots for group immediate children

Automatically add slot tags to immediate children.

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[slots]` | Group auto-tag and suppression. |
| Photoshop Generator | none | No direct equivalent; preserve original expression and warn. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-group-pattern"></a>

### Pattern rename for name, path, bone and slot

Apply wildcard-based propagation to group child directives.

| App | Written as | Notes |
| --- | --- | --- |
| Spine | `[name:prefix*suffix]` | Suppress with [!name] / [!path] / [!bone] / [!slot]. |
| Photoshop Generator | none | Do not attempt to transfer Spine wildcard patterns to Generator. |
| Krita (OCA) | none | No direct equivalent; preserve original expression and warn. |
