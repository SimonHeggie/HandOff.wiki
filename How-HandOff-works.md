# How HandOff works

HandOff works in two steps. Blender renders as usual, and HandOff keeps a copy of each layer. Then it builds every output you asked for from that copy.

![Diagram of the HandOff pipeline from View Layers through the File Output node to the outputs.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/diagrams/pipeline.png)

*The same picture as on the About HandOff page: View Layers, then File Output inputs, then HandOff, then your files.*

<a id="view-layers"></a>

## One View Layer per layer

A delivered layer is whatever one File Output input receives. In most projects that is one View Layer: its Render Layers node renders only the Collections that View Layer includes. To get a separate layer for the head, make a View Layer that includes only the Head Collection.

**Sync Inputs** does the wiring for you. It creates a Render Layers node for each View Layer, adds an input named after it, and connects them. Run it again after adding or renaming View Layers: it keeps your existing links and input order, adds what is missing, renames inputs whose View Layer was renamed, and tells you about inputs it removed.

You can also wire inputs by hand, for example through compositor nodes such as a Blur. HandOff follows each input back to its source View Layer to work out its folder. Artwork that passes through compositor effects is delivered as rendered pixels, because the effect only exists in the render.

![The Hatshepsut scene in Blender. Render Layers pass through the Compositor into a File Output node, with HandOff output controls beside the character preview and named View Layers.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/showcase/hatshepsut-compositor.webp)

*The production scene in Blender. The File Output node on the left receives the layers shown on the right, including the eye passes and the separate Shine effect. Multiple exports are enabled on the same node.*

<a id="render"></a>

## Rendering: F12 and Ctrl+F12

- `F12` (Render Image) exports the current frame as a still.
- `Ctrl`+`F12` (Render Animation) exports the frame range as an animation: a PSD timeline, an OCA project, one animated SVG, a BLEND project with image sequences, or numbered images. See [Animation and frame reuse](https://github.com/SimonHeggie/HandOff/wiki/Animation-and-frame-reuse).

While Blender renders, HandOff saves each layer into a **job folder**. When the render finishes, it builds the outputs in a separate background process, one output at a time. The panel's status line shows progress and a chime plays when it is done. Blender's own File Output files are written as usual alongside.

<a id="job-folder"></a>

## The job folder and Re-Export

Because the render is kept, you can change output settings, names or tags afterwards and click **Re-Export** to rebuild the files without rendering again. See [Re-Export and the cache](https://github.com/SimonHeggie/HandOff/wiki/Re-Export-and-the-cache), which also says where job folders are kept.

<a id="outputs"></a>

## Outputs

Each **Add Format Output** adds one output: one format written to one folder. A node can have as many as you like, for example a PSD for the painter, an OCA for the animator and an SVG for the designer. Each output has its own options. The icon next to an output's name switches it on and off without deleting it, and the arrows reorder the list.

All outputs share the same layers, folders, names and tags, so they agree with each other.

<a id="check"></a>

## Check before you render

**Check Export Status** reads your node, inputs and Collections and reports, under **Diagnostics**:

- the folder path each input will get;
- names or tags that a chosen **Tag Compatibility** cannot convert;
- problems such as an input with no source.

After an export, **Diagnostics** also shows notices from the export itself, for example a blend mode that had to be approximated, and how long each output took. **Additional Output Paths** lists the exact files each output will write.

<a id="special-inputs"></a>

## Special cases

- **Combined:** an input named `Combined` outside any Collection is treated as a picture of the whole scene. It is delivered hidden, as a placement guide.
- **A View Layer turned off for rendering** (Use for Rendering off): HandOff reuses its last render if one matches, and otherwise delivers a hidden empty layer, so the layer list stays the same.
- **Format Override** (in **Cache**): lets HandOff switch the File Output to the precision it needs while rendering. Leave it on.
