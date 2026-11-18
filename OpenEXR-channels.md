# OpenEXR channels

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/openexr.html). Keep edits in the source manual; this wiki copy is generated automatically.

Choose a chapter[Your first export](https://github.com/SimonHeggie/HandOff/wiki/Getting-started)[Choose a format](https://github.com/SimonHeggie/HandOff/wiki/Choose-a-format)[Collections and layers](https://github.com/SimonHeggie/HandOff/wiki/Collection-hierarchy)[Export directives](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives)[Layer blend modes](https://github.com/SimonHeggie/HandOff/wiki/EXR-suffixes-and-blending)[Animation (.OCA)](https://github.com/SimonHeggie/HandOff/wiki/OCA-export)[Vector artwork (.SVG)](https://github.com/SimonHeggie/HandOff/wiki/SVG-and-vector-artwork)[Deliver fonts](https://github.com/SimonHeggie/HandOff/wiki/Fonts)[Retry and troubleshooting](https://github.com/SimonHeggie/HandOff/wiki/Recovery-and-troubleshooting)[PSD/PSB colour and precision](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB-colour)[Naming compatibility](https://github.com/SimonHeggie/HandOff/wiki/Tag-compatibility)[Spine naming reference](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives)[Photoshop Generator names](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator)[OpenEXR channels](https://github.com/SimonHeggie/HandOff/wiki/OpenEXR-channels)[Sources and credits](https://github.com/SimonHeggie/HandOff/wiki/Sources-and-credits)
<a id="exr"></a>

## OpenEXR channels and passes

OpenEXR stores named image channels, conventionally grouped using `Layer.Channel`. The [HandOff dot suffixes](https://github.com/SimonHeggie/HandOff/wiki/EXR-suffixes-and-blending) are interpreted during layered-document export.

<a id="exr-channels"></a>

### Channel names

| Channel | Category | Meaning | Status |
| --- | --- | --- | --- |
| `R` | color | Red channel | defined |
| `G` | color | Green channel | defined |
| `B` | color | Blue channel | defined |
| `A` | alpha | Opacity/alpha; normally premultiplied colors | defined |
| `Y` | luminance | Luminance in Y/RY/BY representation | recommended |
| `RY` | chroma | Red relative to luminance | recommended |
| `BY` | chroma | Blue relative to luminance | recommended |
| `AR` | alpha | Per-channel red alpha | recommended |
| `AG` | alpha | Per-channel green alpha | recommended |
| `AB` | alpha | Per-channel blue alpha | recommended |
| `Z` | depth | Front depth; special meaning in deep samples | reserved-deep |
| `ZBack` | depth | Back depth of deep sample | reserved-deep |
| `RA` | alpha | Per-channel red alpha in deep samples | reserved-deep |
| `GA` | alpha | Per-channel green alpha in deep samples | reserved-deep |
| `BA` | alpha | Per-channel blue alpha in deep samples | reserved-deep |
| `id` | identifier | Deep sample object identifier | reserved-deep |

<a id="exr-patterns"></a>

### Layer and channel patterns

| Pattern | Meaning |
| --- | --- |
| `R | G | B | A` | Base layer colour channels |
| `{layer}.R | {layer}.G | {layer}.B | {layer}.A` | Layer name is everything before the final dot |
| `{outer}.{inner}.R` | Dot-delimited channel prefix encodes nested EXR layer names |
| `{layer}.{view}.R` | Single-part multi-view channels; view position is penultimate |
| `part name / view attribute` | Multipart files identify parts and optionally views via header attributes |
| `CryptoObject00.R | CryptoMaterial00.G` | Cryptomatte identifies masks through layer channels and EXR header metadata |

<a id="exr-passes"></a>

### Blender render passes

| Category | Pass |
| --- | --- |
| image | `Combined` |
| image | `Alpha` |
| data | `Depth (Z)` |
| data | `Mist` |
| data | `Position` |
| data | `Normal` |
| data | `Vector` |
| data | `UV` |
| data | `Object Index` |
| data | `Material Index` |
| diffuse | `Diffuse Direct` |
| diffuse | `Diffuse Indirect` |
| diffuse | `Diffuse Color` |
| glossy | `Glossy Direct` |
| glossy | `Glossy Indirect` |
| glossy | `Glossy Color` |
| transmission | `Transmission Direct` |
| transmission | `Transmission Indirect` |
| transmission | `Transmission Color` |
| volume | `Volume Direct` |
| volume | `Volume Indirect` |
| other-light | `Emission` |
| other-light | `Environment` |
| other-light | `Ambient Occlusion` |
| other-light | `Shadow Catcher` |
| mask | `Cryptomatte Object` |
| mask | `Cryptomatte Material` |
| mask | `Cryptomatte Asset` |
| custom | `Shader AOV Color` |
| custom | `Shader AOV Value` |
| denoising | `Denoising Normal` |
| denoising | `Denoising Albedo` |
