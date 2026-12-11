# PNG, TIFF, JPEG and EXR

PNG, TIFF, JPEG and EXR outputs write one image per layer, or one combined image with Flatten Image. Animations write numbered images.

<a id="when"></a>

## When to use them

- **PNG**: layers with transparency for any app or game engine.
- **TIFF**: high bit depth images for print or compositing.
- **JPEG**: previews. JPEG has no transparency.
- **EXR**: scene-linear high dynamic range, for compositing.

<a id="setup"></a>

## Set it up

![The HandOff panel with a PNG output expanded, showing File Format, Color Depth, Flatten Image, Still Frame, Use document resolution and Save as Render.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/screens/panel-png.png)

*A PNG output.*

| Control | Default | What it does |
| --- | --- | --- |
| **Use document resolution** | On | PNG, TIFF and JPEG: keeps the full canvas. Off trims each image to its visible pixels. |

| Format | Color Depth |
| --- | --- |
| PNG, TIFF | 8-bit or 16-bit |
| JPEG | 8-bit |
| EXR | 16-bit (half float) or 32-bit (float) |

<a id="result"></a>

## What you get

Each file is named after the File Output's file name and the layer, in the same order as Blender's own File Output. Animations add the frame number at the end, so image-sequence importers find the sequence:

```
Character_Body.png            F12, one layer
Character_Body_0001.png       Ctrl+F12, frame 1
Character_Shadow_0001.png     the View Layer Shadow.multiply, frame 1
```

All tags are removed from file names, blend tags included: an image cannot store a blend mode, so use PSD, OCA or SVG when blends matter. With **Flatten Image** on you get a single combined image per frame. Each format's file is written whole and then moved into place, so a half-written file never replaces a good one.

![A full Hatshepsut pose alongside the separately exported head, left forearm and sceptres on transparent backgrounds.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/showcase/hatshepsut-image-assets.webp)

*The combined Hatshepsut render and three individual PNG assets. Each isolated drawing can be delivered on its own for paint-over or cut-out animation.*

<a id="exr"></a>

## EXR notes

EXR files store scene-linear values with premultiplied alpha. **Save as Render** does not apply to EXR. Each layer is a separate single-layer EXR.

OpenEXR names channels as `Layer.Channel`, for example `Diffuse.R`. That dot is part of the EXR format and unrelated to HandOff's naming tags. For reference:

<a id="exr-channel-names"></a>

### Channel names

| Channel | Kind | Meaning |
| --- | --- | --- |
| `R` | color | Red channel |
| `G` | color | Green channel |
| `B` | color | Blue channel |
| `A` | alpha | Opacity/alpha; normally premultiplied colors |
| `Y` | luminance | Luminance in Y/RY/BY representation |
| `RY` | chroma | Red relative to luminance |
| `BY` | chroma | Blue relative to luminance |
| `AR` | alpha | Per-channel red alpha |
| `AG` | alpha | Per-channel green alpha |
| `AB` | alpha | Per-channel blue alpha |
| `Z` | depth | Front depth; special meaning in deep samples |
| `ZBack` | depth | Back depth of deep sample |
| `RA` | alpha | Per-channel red alpha in deep samples |
| `GA` | alpha | Per-channel green alpha in deep samples |
| `BA` | alpha | Per-channel blue alpha in deep samples |
| `id` | identifier | Deep sample object identifier |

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

| Pass family | Blender pass |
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
