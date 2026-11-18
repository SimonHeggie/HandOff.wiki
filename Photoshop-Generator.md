# Photoshop Generator names

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/generator.html). Keep edits in the source manual; this wiki copy is generated automatically.

<a id="generator"></a>

## Photoshop Generator

Photoshop Generator uses layer and group filenames to specify image assets. Select Generator tag compatibility for destinations that require that syntax.

<a id="tag-asset-format"></a>

### Generate named asset / file format

Generate one asset file with an explicit image format. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **Photoshop Generator** | native | `Icon.png` | - | generator filename | These names activate Generator when enabled and PSD saved. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

**Caution:** SVG generation from raster content does not create genuinely editable vector artwork.

<a id="tag-asset-multiple"></a>

### Multiple assets from a single layer

Export alternative formats/sizes from one layer. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **Photoshop Generator** | native | `Icon.png,Icon.jpg` | - | generator filename | Comma and plus both separate asset specifications. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-asset-scale"></a>

### Generated asset relative scale

Resize output asset while leaving PSD source pixels unchanged. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | none | - | - | Spine attachment transform | Spine inverse attachment scale controls the attachment transform. Generator asset sizing is set through filenames. |
| **Photoshop Generator** | native | `200% Logo.png` | - | generator filename | Percentage prefix followed by space. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-asset-dimensions"></a>

### Absolute asset dimensions

Set generated asset width, height or proportional wildcard dimensions. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **Photoshop Generator** | native | `100x100 Icon.png` | - | generator filename | Units px/in/cm/mm; cannot combine absolute and percentage size. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-asset-quality"></a>

### JPEG quality

Encode JPEG output quality in a generated filename. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **Photoshop Generator** | native | `Hero.jpg80%` | - | generator filename | JPEG 1-10 or 1%-100%; no suffix defaults to 90%. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-asset-depth"></a>

### PNG variant

Select PNG-8 indexed, PNG-24 RGB or PNG-32 RGBA Generator asset. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **Photoshop Generator** | native | `Icon.png24` | - | generator filename | Default png32. These options control PNG channel variants and do not specify per-channel bit depth. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

**Caution:** Never translate png32 to 32-bit-float; Generator png32 is 32 total bits (8 RGBA).
