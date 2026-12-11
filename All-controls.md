# All controls

Every HandOff control, where to find it, and its default. Format chapters explain when to use each one.

<a id="node"></a>

## File Output node panel

Compositor, select the File Output node, sidebar (`N`), **Node** tab, **HandOff - Additional Exports**.

| Control | Default | What it does |
| --- | --- | --- |
| **HandOff** | Off | Turns HandOff on for this File Output node. Blender keeps writing its own files either way. |
| **Sync Inputs** | (button) | Adds one input per View Layer, connected to a Render Layers node, and renames inputs whose View Layer was renamed. Existing links and order are kept. |
| **Completion Chime Volume** | 1 | Volume of the sound played when an export finishes. 0 turns it off. |
| **Trim whitespace** | On | Crops each layer to its visible pixels and stores where it sits, so it opens in the same place. |
| **Padding** | 1 px | Transparent pixels kept around trimmed artwork. |
| **Add Format Output** | (button) | Adds an output. Each output writes one format to one folder. |

<a id="output"></a>

## Every output

These appear on each output you add, for all formats except FONTS.

| Control | Default | What it does |
| --- | --- | --- |
| **Directory** | // | Folder for this output. // means next to the saved .blend file. |
| **Custom Name** | Off | Name the file yourself instead of using the File Output node's file name. |
| **File Format** | .PSD | The format this output writes. |
| **Color Depth** | 8-bit | 8-bit suits most artwork. 16-bit and 32-bit keep more precision where the format supports it. |
| **Flatten Image** | Off | Writes one combined image instead of layers. |
| **Still Frame** | Off | Writes one frame, chosen in Frame, even after an animation render. |
| **Use Groups** | On | Turns Collections into folders. In VSE BLEND setups this is called Use Meta Strips. |
| **Tag Compatibility** | No Conversion | Rewrites naming tags for Spine, Photoshop Generator or Krita. See Spine, Generator and Krita names. |
| **Save as Render** | On | Applies the scene's view transform and look, as Blender's own Save as Render does. |

<a id="psd"></a>

## PSD and PSB

| Control | Default | What it does |
| --- | --- | --- |
| **Fixed Crop Across Frames** | Off | Gives every drawing of a layer the same crop. Shown when Trim whitespace is on. |
| **PSD Compression** | Automatic | How pixel data is compressed. Automatic suits all tested apps. |
| **Rasterise Grease Pencil** | Off | Writes Grease Pencil and text as pixels instead of editable vectors. |
| **Use Principled Colour for Text** | Off | Keeps text with a plain Principled material editable, using its Base Color. |
| **Link Vector Files** | Off | Smart Objects link to SVG files next to the PSD instead of storing them inside it. |
| **Save SVG Files** | Off | Also saves each embedded SVG as a separate file. |
| **Assets Folder** | Empty | Folder for saved or linked SVG files. Empty uses <document name>.assets. |
| **Keep Single GP Layer Groups** | Off | Keeps a folder for a Grease Pencil object's only layer (often named "Converted Layer"). |

<a id="svg"></a>

## SVG

| Control | Default | What it does |
| --- | --- | --- |
| **Rasterise Grease Pencil** | Off | Writes Grease Pencil and text as pixels instead of editable paths. |
| **Use Principled Colour for Text** | Off | Keeps text with a plain Principled material editable, using its Base Color. |
| **Target App** | Inkscape | The app that will open the file. Sets layer names and how blend modes SVG lacks are drawn. |
| **One SVG Per Frame** | Off | Writes one SVG per frame instead of one SVG holding every frame. |
| **Root Group** | Authored Collections | Authored Collections uses your folders as they are. Custom Root wraps everything in one named group. |
| **Keep Single GP Layer Groups** | Off | Keeps a group for a Grease Pencil object's only layer. |

<a id="oca"></a>

## OCA

| Control | Default | What it does |
| --- | --- | --- |
| **Don't Generate OCA Parent Folder** | Off | Writes the OCA file and its folders straight into Directory instead of inside a <name>.oca folder. |
| **Ignore hidden layers** | Off | Leaves out hidden layers instead of exporting them hidden. |
| **Ignore background layer** | On | Leaves out a View Layer you marked as the OCA background. |
| **Write template image** | Off | Also writes a PNG of the whole picture. |
| **Use document resolution** | Off | Stores every image at full canvas size instead of trimmed. |
| **Scale** | 100% | Scales images, canvas and positions together. Enlarging does not add detail. |
| **Rasterise Grease Pencil** | Off | Uses rendered images instead of SVG drawings for Grease Pencil. |
| **Keep Alternative Artwork** | Off | Keeps the other version (PNG or SVG) of each drawing as a companion file. |
| **Half-float EXR (F16)** | Off | At 32-bit, stores EXR images as half float to save space. |
| **Keep Single GP Layer Groups** | Off | Keeps a group for a Grease Pencil object's only layer. |
| **Number Unchanging Drawings** | Off | Adds a frame number to layers that never change (Hood.png becomes Hood_00000.png). |

<a id="blend"></a>

## BLEND

| Control | Default | What it does |
| --- | --- | --- |
| **Setup** | VSE Baked | Scene Contents, VSE Scene Strips, VSE Baked or VSE Hybrid. See BLEND projects. |
| **Artwork Format** | Automatic | Image format for the project's media. Automatic uses half-float EXR for new renders. |
| **Separate Layers by Scene** | Off | VSE Scene Strips and Hybrid: one scene per layer instead of one scene with a View Layer per layer. |
| **Keep Source Camera Position** | Off | Scene Contents: keeps the camera where it was instead of moving it to the world centre. |
| **Use Folders** | On | Puts media files in folders that follow your Collections. |
| **Custom Media Folder** | Off | Choose the media folder name (Media Folder). Off uses Textures. |
| **Fixed Crop Across Frames** | Off | Gives every drawing of a layer the same crop. Shown when Trim whitespace is on. |
| **Number Unchanging Drawings** | Off | Adds a frame number to layers that never change. |

<a id="images"></a>

## PNG, TIFF, JPEG and EXR

| Control | Default | What it does |
| --- | --- | --- |
| **Use document resolution** | On | PNG, TIFF and JPEG: keeps the full canvas. Off trims each image to its visible pixels. |

<a id="fonts"></a>

## FONTS

| Control | Default | What it does |
| --- | --- | --- |
| **Find Missing Font Files** | On | Looks in Font Search Folder for fonts Blender cannot find. It never swaps in a different font. |
| **Font Search Folder** | System fonts | Where to look for missing fonts. Starts at your system font folder. |

<a id="cache"></a>

## Cache section

At the bottom of the node panel. See [Re-Export and the cache](https://github.com/SimonHeggie/HandOff/wiki/Re-Export-and-the-cache).

| Control | Default | What it does |
| --- | --- | --- |
| **Format Override** | On | Lets HandOff switch the File Output to the precision it needs while rendering. |
| **Capture in Job Folder** | Off | Writes the File Output's own images into HandOff's job folder instead of its directory. |
| **Job Folder** | Latest render | The saved render to rebuild from. Each render fills this in with its own job folder. |
| **Re-Export** | (button) | Builds every enabled output again from the job folder, without rendering. |
| **Clear Cache** | (button) | Deletes older job folders. The selected one is kept unless Clear all is on. |
| **Clear all** | Off | Clear Cache also deletes the selected job folder. |

<a id="frame-selection"></a>

## Frame Selection

Output Properties, Frame Range, **HandOff - Frame Selection**. These settings belong to the scene and apply to every output. See [Frame reuse](https://github.com/SimonHeggie/HandOff/wiki/Animation-and-frame-reuse#frame-reuse).

| Control | Default | What it does |
| --- | --- | --- |
| **Frame Selection** | Visual tolerance | Off keeps every frame. Exact duplicates reuses identical drawings. Visual tolerance also reuses drawings that only differ by tiny render noise. |
| **Frame Difference Sensitivity** | 50% | How different a frame must look to count as a new drawing. Lower reuses more; 100% only reuses exact matches. |
| **Max Projected Motion (px)** | 0.1 | Movement on screen larger than this always counts as a new drawing. |
| **Max Deformation (px)** | 0.1 | Shape changes larger than this always count as a new drawing. |

<a id="oca-panels"></a>

## OCA panels

View Layer Properties, **HandOff - OCA Authoring**, and Collection Properties, **HandOff - OCA Group**. Described in [OCA](https://github.com/SimonHeggie/HandOff/wiki/OCA#authoring).

<a id="experimental"></a>

## Experimental

Render Properties, Performance, **HandOff (Experimental)**. See [Experimental render options](https://github.com/SimonHeggie/HandOff/wiki/Animation-and-frame-reuse#experimental).

| Control | Default | What it does |
| --- | --- | --- |
| **Use HandOff Scheduler (EXPERIMENTAL)** | Off | Renders only the frames and layers that changed, for supported OCA scenes. Needs Developer Extras. |
| **Use AutoCrop RenderRegion (EXPERIMENTAL)** | Off | Renders only the area that contains artwork. Benchmark it before relying on it. |

<a id="preferences"></a>

## Add-on preferences

**Open HandOff User Manual** opens this manual. It is in Edit > Preferences > Add-ons, under HandOff.
