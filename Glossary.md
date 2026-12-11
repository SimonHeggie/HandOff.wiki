# Glossary

| Term | Meaning |
| --- | --- |
| Add (Linear Dodge) | A blend mode that adds a layer's colour to what is below, brightening it. Photoshop calls it Linear Dodge (Add). |
| Clone | In SVG and OCA, a copy that refers to an original instead of storing the drawing again. |
| Collection | Blender's way of grouping objects. HandOff turns Collections into folders. |
| Drawing | One distinct image of a layer. A held drawing covers several frames. |
| Exposure | How many frames a drawing stays on screen. |
| File Output node | The Compositor node that writes images. HandOff adds its panel to this node. |
| Job folder | Where HandOff keeps a render's layers so Re-Export can rebuild files later. |
| Meta Strip | A group of strips in Blender's Video Sequencer. BLEND VSE setups use them as folders. |
| OCA | Open Cel Animation, an open format for layered animation, read by Krita through a plug-in. |
| Output | One entry added with Add Format Output: one format, one folder, its own options. |
| Pass Through | A folder that does not isolate its contents, so each layer inside blends with everything below. |
| PSB | Photoshop's large document format, for documents too big for PSD. |
| Re-Export | Rebuilding outputs from a job folder without rendering. |
| Scene-linear | Colour values proportional to light, as Blender renders internally. Can go above 1.0. EXR stores them. |
| Smart Object | A Photoshop layer that contains another file, here an SVG. |
| Tag | A suffix on a name, such as `.merge` or `.multiply`, that tells HandOff how to deliver it. |
| Trim | Cropping an image to its visible pixels while keeping its position. |
| Video Group | A Photoshop timeline folder whose clips play one after another on one track. |
| View Layer | A Blender render pass of a chosen set of Collections. One View Layer usually becomes one delivered layer. |
| View transform | How Blender maps rendered light to screen colours, for example AgX. Save as Render applies it. |
