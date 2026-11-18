# Photoshop Generator names

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/generator.html). Keep edits in the source manual; this wiki copy is generated automatically.

Choose a chapter[Your first export](https://github.com/SimonHeggie/HandOff/wiki/Getting-started)[Choose a format](https://github.com/SimonHeggie/HandOff/wiki/Choose-a-format)[Collections and layers](https://github.com/SimonHeggie/HandOff/wiki/Collection-hierarchy)[Export directives](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives)[Layer blend modes](https://github.com/SimonHeggie/HandOff/wiki/EXR-suffixes-and-blending)[Animation (.OCA)](https://github.com/SimonHeggie/HandOff/wiki/OCA-export)[Vector artwork (.SVG)](https://github.com/SimonHeggie/HandOff/wiki/SVG-and-vector-artwork)[Deliver fonts](https://github.com/SimonHeggie/HandOff/wiki/Fonts)[Retry and troubleshooting](https://github.com/SimonHeggie/HandOff/wiki/Recovery-and-troubleshooting)[PSD/PSB colour and precision](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB-colour)[Naming compatibility](https://github.com/SimonHeggie/HandOff/wiki/Tag-compatibility)[Spine naming reference](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives)[Photoshop Generator names](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator)[OpenEXR channels](https://github.com/SimonHeggie/HandOff/wiki/OpenEXR-channels)[Sources and credits](https://github.com/SimonHeggie/HandOff/wiki/Sources-and-credits)
<a id="generator"></a>

## Photoshop Generator names

Optional naming compatibility. HandOff does not run Photoshop Generator; Photoshop interprets these expressions after opening the document.

Photoshop Generator uses layer and group filenames to specify image assets. Select Generator tag compatibility for destinations that require that syntax.

<a id="tag-asset-format"></a>

### Generate named asset / file format

Generate one asset file with an explicit image format. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | none | - | No direct equivalent; preserve original expression and warn. |
| **Photoshop Generator** | native | `Icon.png` | These names activate Generator when enabled and PSD saved. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

**Caution:** SVG generation from raster content does not create genuinely editable vector artwork.

<a id="tag-asset-multiple"></a>

### Multiple assets from a single layer

Export alternative formats/sizes from one layer. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | none | - | No direct equivalent; preserve original expression and warn. |
| **Photoshop Generator** | native | `Icon.png,Icon.jpg` | Comma and plus both separate asset specifications. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

<a id="tag-asset-scale"></a>

### Generated asset relative scale

Resize output asset while leaving PSD source pixels unchanged. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | none | - | Spine inverse attachment scale controls the attachment transform. Generator asset sizing is set through filenames. |
| **Photoshop Generator** | native | `200% Logo.png` | Percentage prefix followed by space. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

<a id="tag-asset-dimensions"></a>

### Absolute asset dimensions

Set generated asset width, height or proportional wildcard dimensions. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | none | - | No direct equivalent; preserve original expression and warn. |
| **Photoshop Generator** | native | `100x100 Icon.png` | Units px/in/cm/mm; cannot combine absolute and percentage size. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

<a id="tag-asset-quality"></a>

### JPEG quality

Encode JPEG output quality in a generated filename. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | none | - | No direct equivalent; preserve original expression and warn. |
| **Photoshop Generator** | native | `Hero.jpg80%` | JPEG 1-10 or 1%-100%; no suffix defaults to 90%. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

<a id="tag-asset-depth"></a>

### PNG variant

Select PNG-8 indexed, PNG-24 RGB or PNG-32 RGBA Generator asset. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | none | - | No direct equivalent; preserve original expression and warn. |
| **Photoshop Generator** | native | `Icon.png24` | Default png32. These options control PNG channel variants and do not specify per-channel bit depth. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

**Caution:** Never translate png32 to 32-bit-float; Generator png32 is 32 total bits (8 RGBA).
