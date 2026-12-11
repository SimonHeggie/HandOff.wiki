# Choose a format

<a id="formats"></a>

## Choose by what you need to edit

| You need | Choose | What to keep together |
| --- | --- | --- |
| Layered paint or supported native vector/text artwork | **.PSD** | The PSD. Its SVG sources are embedded in it. PSD switches to PSB when its limits require it. |
| A large Photoshop document | **.PSB** | The PSB, with its SVG sources embedded. |
| Layered animation with a PSD Video Timeline | **.PSD / .PSB** | The PSD or PSB, with its SVG sources embedded. |
| Layered animation interchange | **.OCA** | The OCA document and every referenced asset folder. |
| Editable Blender scenes or sequencer projects | **.BLEND** | The generated BLEND and its adjacent media folder. |
| Editable supported GP/Curve/Text paths | **.SVG** | The SVG; raster fallbacks are embedded. Font files may still be required for live text. |
| Ordinary images | **.PNG / .TIFF / .JPEG** | The exported image files. JPEG discards transparency. |
| HDR pixels or render passes | **.EXR** | The EXR files; verify how your receiving application interprets the channels. |
| Fonts used by Blender text | **FONTS** | The `.fonts.json` inventory and companion `.fonts` folder. |

**Start with 8-bit output** for normal character artwork. Choose higher precision when you need it, and check the file in your receiving application. A format’s theoretical features are not a promise that HandOff writes all of them.

<a id="layers-or-flat"></a>

## Separate layers or a composite?

**Flatten Image** makes a composite. Leave it off to preserve available layers. **Use Groups** retains the Collection-derived hierarchy where the destination supports it.

<a id="blend-setups"></a>

## Choose a BLEND setup

Use **Add Format Output**, select **BLEND**, then choose a **Setup**. Open the generated project with its matching media folder.

- **Scene Contents** creates editable artwork planes and supported native Grease Pencil collections, rendered with EEVEE using Blended materials. Normal, Add, Multiply, Screen and Hard Light blend in scene-linear light. Other modes use the closest available material blend (for example Overlay as Hard Light, Darken as Multiply, Lighten as Screen), and each substitution is listed in the notices. Over transparent areas, Add, Screen and Multiply keep Blender's transparency instead of PSD coverage.
- **VSE Scene Strips** opens an editable sequencer project with Scene Strips. Compatible raster layers share a scene with separate View Layers. **Separate Layers by Scene** requests independent scenes.
- **VSE Baked** creates image strips and sequences from captured pixels. It uses raster media for Grease Pencil.
- **VSE Hybrid** combines image strips with native scenes for eligible sources such as verified Grease Pencil.

Native Grease Pencil transfer requires verified dependencies and matching camera and canvas settings. VSE uses Darken for Multiply. Some native Grease Pencil blends use Alpha Over to preserve foreground coverage. Review the notices for substitutions. Use F12 for a still or Ctrl+F12 for the animation range.

Portable media can use PNG or supported scene-linear OpenEXR. PNG uses display or render colour settings. EXR retains linear samples with a recorded alpha association. Keep the media path beside the project. Use Folders controls its directory hierarchy.

When Scene Contents transfers native Grease Pencil, the camera is placed at the centre of the world: X and Z are 0, it looks along +Y, and the nearest artwork sits at Y = 0 with further layers deeper. Each Grease Pencil Collection is parented to an Empty named `<Collection> Root`, and those Empties and the artwork planes are parented to the camera, so moving the camera moves the whole picture. This suits Spine and other 2D rigs. The render does not change. If any object has a constraint, the camera stays where it was, because a constraint can depend on world position. Enable **Keep Source Camera Position** to keep the camera where it was in the source scene; the original position is also stored on the camera as a custom property.

Every setup renders single-layer OpenEXR (RGBA, half float, ZIP, scene-linear) with minimal metadata, at the source resolution, frame range and frame rate, including fractional rates such as 23.976. Renders go to `render/<document name>_#####` beside the BLEND, written by the Document scene where there is one (Scene Strips, Hybrid). The VSE master beside it and other generated scenes add their scene name, for example `render/<document name>_Comp_#####`, so they never overwrite those frames. Multilayer EXR and other formats remain available in Blender's Output Properties.
