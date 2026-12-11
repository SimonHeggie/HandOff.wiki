# BLEND projects

A BLEND output builds a new Blender project from your artwork: a scene you can rig, or a Video Sequencer project you can edit. It opens in plain Blender, without HandOff.

<a id="when"></a>

## When to use it

- You want to rig or animate the artwork in Blender, for example for Spine-style cut-out animation.
- An editor will cut or retime the artwork in Blender's Video Sequencer.
- You want a self-contained Blender project to archive or hand over.

<a id="setups"></a>

## Choose a setup

![Diagram comparing the four BLEND setups: Scene Contents, VSE Scene Strips, VSE Baked (the default) and VSE Hybrid, with what each contains and what it is best for.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/diagrams/blend-setups.png)

*The four setups. VSE Baked is the default.*

| Setup | What it builds | Good for |
| --- | --- | --- |
| Scene Contents | A 3D scene: image planes for rendered layers and the original Grease Pencil, in depth order, rendered with EEVEE. Blend modes work as in Blender (see [Blend modes](https://github.com/SimonHeggie/HandOff/wiki/Blend-modes#by-format)). | Rigging and editing the artwork itself. |
| VSE Scene Strips | A Video Sequencer project where each layer is a Scene Strip rendering live. Compatible layers share a scene as separate View Layers; **Separate Layers by Scene** gives each its own scene. | Editing timing while the artwork stays live. |
| VSE Baked | A Video Sequencer project made of image strips from the render. Grease Pencil becomes pixels. | A portable project that opens anywhere and plays quickly. |
| VSE Hybrid | Image strips, with live scenes for sources that can transfer safely, such as verified Grease Pencil. | Mixing the two. |

![The four Hatshepsut Blender exports, showing camera renders and the difference between image planes, scene strips, image strips and the hybrid of the two.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/showcase/hatshepsut-blender-setups.webp)

*Four projects from the Hatshepsut capture. VSE Scene Strips shows selected tracks from the project. The other three panels show Blender renders. In Hybrid, Shine stays live as a Grease Pencil scene alongside 19 image strips.*

Grease Pencil only transfers as native Grease Pencil when HandOff can confirm its camera and canvas match. Otherwise it is delivered as images, and the notices say why.

<a id="setup"></a>

## Set it up

![The HandOff panel with a BLEND output expanded, showing Setup set to Scene Contents, Artwork Format Automatic, Keep Source Camera Position, Use Folders, Custom Media Folder, Still Frame, Fixed Crop Across Frames, Use Groups, Number Unchanging Drawings and Save as Render.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/screens/panel-blend.png)

*A BLEND output with the Scene Contents setup.*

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

In the VSE setups, **Use Groups** is called **Use Meta Strips**: Collections become Meta Strips.

<a id="result"></a>

## What you get

```
Character.blend
Textures/                    media, in folders that follow your Collections
render/                      created when you render the new project
  Character_00001.exr ...
```

Keep `Textures/` next to the .blend. In the example scene, Scene Contents needs no media at all, because every layer transfers as native Grease Pencil.

Every setup is ready to render: single-layer OpenEXR (RGBA, half float, ZIP, scene-linear) at the source resolution, frame range and frame rate, into `render/<document name>_#####`. Other generated scenes add their name, for example `render/Character_Comp_#####`, so nothing overwrites anything else. Change the format in Output Properties if you need something else.

<a id="camera"></a>

## Scene Contents camera

![Side view diagram: the camera sits before Y = 0 looking along +Y. The nearest artwork, Glow, is at Y = 0 and Head, Body, Shadow and Background sit progressively deeper. Artwork and Collection Root Empties are parented to the camera.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/diagrams/camera-rig.png)

*Scene Contents places the camera at the world centre, looking along +Y, with the front layer at Y = 0.*

When Scene Contents transfers native Grease Pencil, the camera is moved to the centre of the world: X and Z are 0 and it looks along +Y, the same orientation Bluik Plus uses. The nearest artwork sits at Y = 0 and further layers sit deeper. Each Grease Pencil Collection is parented to an Empty named `<Collection> Root`, and the Empties and image planes are parented to the camera, so moving the camera moves the whole picture. The render looks the same. This layout suits Spine-style 2D rigs.

- **Keep Source Camera Position** leaves the camera where it was in your scene. The original position is also stored on the camera as a custom property.
- If any object has a constraint, the camera stays where it was, because a constraint can depend on world position.

<a id="media"></a>

## Media format and colour

**Artwork Format** sets the image format for media. Automatic uses half-float EXR for new renders, which keeps scene-linear light above 1.0; PNG uses the view transform. EXR media records how its alpha should be read.

<a id="limits"></a>

## Limits

- VSE setups draw Multiply with Darken for now; see [Blend modes](https://github.com/SimonHeggie/HandOff/wiki/Blend-modes#by-format).
- VSE Scene Strips render their source scenes during playback, so playback can be slow on large scenes.
- Scene Contents supports only the camera setups it can verify; others are refused with a notice rather than placed wrongly.
