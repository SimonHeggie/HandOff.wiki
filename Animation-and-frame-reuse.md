# Animation and frame reuse

Press Ctrl+F12 to export the frame range. HandOff stores each different drawing once, holds it for as long as it stays the same, and trims it to its own size without moving it.

<a id="render-animation"></a>

## Export an animation

1. Set the frame range, frame rate and Step in **Output Properties**.
2. Make sure the outputs you want have **Still Frame** off.
3. Press `Ctrl`+`F12`.

| Output | What an animation becomes |
| --- | --- |
| PSD, PSB | A Video Timeline: each layer is a Video Group holding its drawings as clips. See [PSD and PSB](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB#timeline). |
| SVG | One SVG with a group per drawing in each layer. See [SVG](https://github.com/SimonHeggie/HandOff/wiki/SVG#animation). |
| OCA | An OCA project with an image per drawing and its timing. |
| BLEND | A Blender project with image sequences or native Grease Pencil. |
| PNG, TIFF, JPEG, EXR | Numbered images, one per layer per frame. |

An output with **Still Frame** on writes just the frame chosen in **Frame**, even from an animation render. Use it to get a layered still PSD alongside an OCA animation from one render.

![A looping preview of three Hatshepsut poses, moving from crossed sceptres to lowered arms.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/showcase/hatshepsut-pose-preview.webp)

*Three exported poses from Simon Heggie’s Hatshepsut study. Each pose is held here for inspection. See the timing written to [PSD](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB#timeline) and the individual cels written to [OCA](https://github.com/SimonHeggie/HandOff/wiki/OCA#result).*

<a id="frame-reuse"></a>

## Frame reuse

![Diagram: twelve frames of a Body layer show drawing A for frames 1 to 4, B for 5 to 8 and A again for 9 to 12. HandOff stores two drawings and reuses the first for frames 9 to 12.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/diagrams/frame-reuse.png)

*The example scene's Body layer: twelve frames, two stored drawings.*

Hand-drawn animation repeats itself: a drawing is held for several frames, and poses come back. HandOff compares each layer's frames and stores each different drawing once. A held drawing becomes one exposure that lasts several frames, and a drawing that comes back reuses the file it already stored.

In the example scene the Body layer changes on frames 1, 5 and 9, and frame 9 matches frame 1. The OCA output stores `Body_00001.svg` and `Body_00005.svg` and uses the first one twice. In a production test with 21 layers over three frames, PNG-based outputs stored 37 images instead of 63.

Blender still renders every frame. Reuse reduces what is delivered, not render time.

<a id="frame-selection"></a>

### Frame Selection settings

![The HandOff - Frame Selection panel in Output Properties under Frame Range, showing Frame Selection set to Visual tolerance, Frame Difference Sensitivity at 50 percent, and the Advanced motion and deformation limits at 0.100.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/screens/frame-selection.png)

*Output Properties > Frame Range > HandOff - Frame Selection.*

| Control | Default | What it does |
| --- | --- | --- |
| **Frame Selection** | Visual tolerance | Off keeps every frame. Exact duplicates reuses identical drawings. Visual tolerance also reuses drawings that only differ by tiny render noise. |
| **Frame Difference Sensitivity** | 50% | How different a frame must look to count as a new drawing. Lower reuses more; 100% only reuses exact matches. |
| **Max Projected Motion (px)** | 0.1 | Movement on screen larger than this always counts as a new drawing. |
| **Max Deformation (px)** | 0.1 | Shape changes larger than this always count as a new drawing. |

Visual tolerance ignores tiny differences such as render noise along edges. Any real movement or shape change bigger than the Advanced limits always counts as a new drawing. Sensitivity 50% is the tested default; right-click the slider and choose **Reset to Default Value** to return to it.

Every output from one render makes the same decisions when their inputs match. EXR captures keep highlights that 8-bit PNG clips, so a BLEND output can keep a few more drawings than a PSD from the same render. Each job folder keeps a `sequence-analysis` report of which frames were reused.

<a id="trim"></a>

## Trimming and placement

![Diagram: a drawing on a mostly empty 1080 by 1080 canvas is stored as a small image of just the drawing, and opens in the same place in the receiving app.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/diagrams/trim.png)

*Trim whitespace stores small images and keeps them in place.*

**Trim whitespace** (on the node, on by default) crops each drawing to its visible pixels plus **Padding**, and stores where it sits on the canvas, so it opens in the same place at full quality. Each drawing gets its own crop. A drawing that only moves keeps one image and a new position.

- In **OCA**, each frame stores its position.
- In a **PSD timeline**, each clip stores its position.
- In a **Scene Contents BLEND**, position or size changes become stepped Location and Scale keys in a **Crop placement** group. The keys are local, so to move trimmed artwork, move a parent Empty or rig instead of the plane.

Turn on **Fixed Crop Across Frames** on a PSD or BLEND output to give all drawings of a layer the same crop. Files are larger, but there are no position changes. PNG, TIFF and JPEG keep the full canvas unless you turn off **Use document resolution**.

![A forearm drawing from a production export, shown on its full canvas and as its trimmed rectangle.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/alpha-trimming.png)

*A production drawing on its full canvas and as the trimmed image HandOff stores.*

<a id="file-names"></a>

## Drawing file names

Drawings of an animated layer are numbered by the frame where they first appear, with five digits: `Body_00001.png`, `Body_00005.png`. A layer that never changes is written once without a number (`Background.png`). Turn on **Number Unchanging Drawings** (OCA and BLEND) to number those too. PSD timeline clips are numbered from zero in order: `Body_00000`, `Body_00001`.

<a id="experimental"></a>

## Experimental render options

Render Properties has a **HandOff (Experimental)** panel under Performance. Both options are off by default and have not shown a reliable speed-up yet.

| Control | Default | What it does |
| --- | --- | --- |
| **Use HandOff Scheduler (EXPERIMENTAL)** | Off | Renders only the frames and layers that changed, for supported OCA scenes. Needs Developer Extras. |
| **Use AutoCrop RenderRegion (EXPERIMENTAL)** | Off | Renders only the area that contains artwork. Benchmark it before relying on it. |

The scheduler only appears with **Preferences > Interface > Developer Extras** on. When it cannot handle a scene it falls back to Blender's normal animation render. Benchmark both options on your own scene before relying on them.
