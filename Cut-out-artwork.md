# Cut-out artwork and animation

<a id="cutouts"></a>

## Cut-out artwork, placement and frame reuse

Cut-out animation uses separately addressable artwork, canvas positions and timed exposures. These concepts apply to layered animation and skeletal workflows. OCA, PSD Timeline and BLEND use shared artwork comparison. Each format stores its own timing and placement.

![Three Hatshepsut ForeArm_L frames at their exported OCA canvas positions.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/animation-frames.png)

*Actual Hatshepsut OCA assets reconstructed at their saved frame positions. Each retained image can have different bounds; the canvas and placement remain consistent.*

<a id="oca-trimming"></a>

## Trim whitespace without moving the artwork

**Trim Whitespace** removes pixels outside occupied alpha bounds. The OCA frame stores its centre in document coordinates, so a smaller image stays in the correct place. RGB hidden under zero alpha does not define the occupied area. **Save as Render** controls colour handling, not cropping.

When Trim Whitespace is enabled, native BLEND and PSD animation trim each drawing to its own visible bounds, and a drawing that only moves keeps one image. In a Scene Contents BLEND, a changing position or crop size becomes stepped Location or Scale keys in the **Crop placement** group, so the artwork keeps its original pixel density. To move or scale trimmed artwork, transform a parent Empty or rig: the keys are local and follow it. PSD Timeline stores the same placement on its clips. Enable **Fixed Crop Across Frames** on an output when every drawing of a layer should share one crop size. It stores more pixels and adds no placement keys.

![An actual ForeArm_R export in its full canvas and the same occupied rectangle with smaller bounds.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/alpha-trimming.png)

*Bounds diagram derived from the exported ForeArm_R alpha channel. Dimensions shown here describe this example, not every scene.*

Padding adds transparent pixels around trimmed artwork; Scale resamples both artwork and placement. In OCA, padding is inactive when Trim whitespace is disabled or Use document resolution is on.

<a id="compact-cache"></a>

## Shared artwork preparation

Trim whitespace and Padding share a row below Completion Chime Volume in the File Output node sidebar. PNG, JPEG and standalone TIFF default to Use document resolution on; OCA defaults off. PSD and SVG retain document coordinates. Native EXR and font delivery are unchanged.

During publication, supported RGBA PNG cache images are compacted independently of the output crop preference. The job’s compact-raster/manifest.json records source and derivative digests, original canvas dimensions and bounds. Native colour PNGs use occupied alpha bounds. Other cache resources preserve all samples. Exact compact PNG resources share content-addressed storage across frames and positions. Native captures retain every sample for recovery. Compaction reduces working raster dimensions during publication; native render writes remain full-canvas. New compact resources use generic Layer folders and short resource suffixes. Full checksums and original canvas positions remain in the manifest. Renaming authored artwork does not rename its retained cache resources. Experimental alpha-island analysis is disabled by default; existing segmented resources remain readable. Parts are reassembled for destinations requiring one image. Internal cache layout does not change layer names or exposures. The development cache audit tests sample-exact native capture retirement on private replay copies. Exported layer structure remains artist-authored. Full-canvas outputs are reconstructed as needed. Linux publication isolates captured Grease Pencil source preparation from document writers and runs one destination per worker. Each process releases its memory on exit. Resolved SVG source paths are shared across destinations. Matching direct Grease Pencil raster recovery can save both native PNG bit depths from one Render Result. Private direct Grease Pencil snapshots restrict unrelated View Layers before frame evaluation when dependency checks permit; all scene objects remain available. The worker keeps an unrestricted path for unsupported dependencies. Recovered GP PNGs enter the compact working cache during preparation. Separate colour policies and frames retain separate recovery. Exact artwork returns can reuse a resource without merging nonadjacent exposures. Linux systems may grant a temporary sleep inhibitor during HandOff rendering and conversion; system power settings are not changed.

<a id="frame-selection"></a>

## Frame selection (Output Properties)

Open **Output Properties > Frame Range > HandOff - Frame Selection**. These scene-wide settings control **selective sequencing**: artwork reuse in OCA, PSD Timeline and BLEND publication. Blender still renders the requested frame range.

- **Off:** retain each rendered frame image.
- **Exact duplicates:** reuse identical visible artwork.
- **Visual tolerance (default):** reuse insignificant appearance differences while extending the retained artwork exposure. The comparison uses the last retained artwork, not simply the preceding sampled frame.

**Frame Difference Sensitivity** defaults to 50%, equivalent to 25% in v0.7.58/59 and a 3% mean visible-artwork tolerance. Lower values permit more reuse; 100% requires exact visible artwork. The slider is not a literal percentage of changed pixels. Saved values retain their effective thresholds; right-click the slider and choose Reset to Default Value to restore exactly 50%. Local contrast, alpha and independently attributed motion/deformation limits protect meaningful changes. Compositor sources with incomplete spatial attribution use bounded outlier area and canvas-normalised local contrast checks. The two Advanced limits default to 0.1 projected pixels each. Unattributed compositor motion may defer to appearance when attribution is incomplete; zero in either limit retains strict motion checks. Evaluated motion is evidence, not a reconstructed rig.

In the three-frame Hatshepsut test, 21 layers produced 37 resources instead of 63 in PNG destinations. Frame selection reduces the number of delivered artwork resources after rendering. A drawing reused within tolerance stays one exposure on the timeline; the job's `sequence-analysis` report records which frames were reused exactly and which within tolerance.

Destinations from the same render reach the same decisions when their inputs match. 32-bit EXR captures keep bright scene-linear highlights that 8-bit PNG clips, so a BLEND destination can keep a few more drawings than PSD or OCA from the same render. Matching destinations in one publication share the comparison work instead of repeating it.

<a id="render-optimisation"></a>

## Experimental rendering options

Render Properties contains the **HandOff (Experimental)** panel, including **Use HandOff Scheduler (EXPERIMENTAL)**. It is off by default and requires Preferences > Interface > Developer Extras. With Developer Extras off, the scheduler does not run even if a project saved the checkbox on. Ordinary Ctrl+F12 uses Blender animation rendering when the scheduler is unavailable or disabled. Supported experimental jobs can selectively acquire sources and replay cached compositor inputs; an unsupported preflight falls back to native rendering. An error after scheduling begins is not automatically retried as a native render. No general speedup is claimed.

**Use AutoCrop RenderRegion (EXPERIMENTAL)** estimates a single camera-space union across enabled View Layers and adds compositor margins. Minimum Pixel Savings (default 20%) is a geometric area threshold, not a measured speed gain. Unsupported effects or insufficient savings use the existing render region. The feature preserves the canvas and restores the original render border; it does not guarantee smaller full-canvas caches. A recent Hatshepsut run fell back on all reported frames. Benchmark on/off before relying on it.
