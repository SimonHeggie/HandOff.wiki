# Your first export

This walk-through exports a small character as a layered PSD. It takes a few minutes and covers the steps you repeat for every project.

**You will end with** a PSD whose layers and folders match your Blender layers and Collections, written each time you render.

<a id="example-scene"></a>

## The example scene

The screenshots use a simple character drawn with Grease Pencil:

- Collections **Character** (with **Head** and **Body** inside), **FX** (with **Shadow** and **Glow**) and **Background**.
- Five View Layers, one per piece of artwork you want as a layer: **Glow.add**, **Head**, **Body**, **Shadow.multiply** and **Background**. Each one includes only its own Collection.

![Blender Outliner showing the Character, FX and Background Collections, with Head and Body inside Character, viewed from the Head View Layer so other Collections are greyed out.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/screens/outliner.png)

*The Outliner while the Head View Layer is active. Only the Head Collection is included; the others are excluded for this View Layer.*

The `.add` and `.multiply` at the end of two names are [naming tags](https://github.com/SimonHeggie/HandOff/wiki/Naming-tags). They set the layer's blend mode in the delivered file.

<a id="steps"></a>

## Steps

1. **Make one View Layer per delivered layer.** In each View Layer, exclude every Collection except the one it should render (the checkbox next to each Collection in the Outliner). Turn on **Film > Transparent** in Render Properties so each layer renders on a clear background.
2. **Add a File Output node.** In the Compositor, add **Output > File Output**. Select it and press `N` to open the sidebar, then open the **Node** tab.
3. **Turn HandOff on.** In the **HandOff - Additional Exports** panel, click **HandOff**.
4. **Click Sync Inputs.** HandOff adds a Render Layers node for each View Layer and connects each one to an input of the File Output node, named after the View Layer.
5. **Check the order.** The File Output inputs, top to bottom, are your layers from top to bottom. Reorder them in the node's **Layers** list if needed.
6. **Add a PSD output.** Click **Add Format Output**. Set **File Format** to **.PSD** and pick a **Directory**. Leave **Use Groups** on to keep your Collections as folders.
7. **Check before rendering.** Click **Check Export Status**. The **Diagnostics** section lists the folder each layer will go in and any problems.
8. **Render.** Press `F12`. When HandOff finishes, the status line says so and a chime plays. Open the PSD from the folder you chose.

![Blender Compositor with five Render Layers nodes named Glow.add, Head, Body, Shadow.multiply and Background, each connected to a File Output node, and the HandOff panel visible in the sidebar.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/screens/compositor.png)

*After Sync Inputs: one Render Layers node per View Layer, connected in order to the File Output node.*

![The HandOff - Additional Exports panel with HandOff turned on and one PSD output expanded, showing Directory, File Format, Color Depth and the PSD options.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/screens/panel-psd.png)

*The panel with one PSD output. Each output you add gets a box like this.*

<a id="result"></a>

## The result

The PSD has these folders and layers, top to bottom. The example is drawn with Grease Pencil, so each delivered layer holds editable shapes rather than pixels:

```
FX-Glow                     folder
  Glow                      folder, Linear Dodge (Add)
    Glow                    the delivered layer
      Glow                  the Grease Pencil object
        Glow                editable shape
Character                   folder
  Head                      folder
    Head                    the delivered layer
      Head                  the Grease Pencil object
        Face  (4 shapes)    face fill, outline and two eyes
  Body                      folder
    Body                    the delivered layer
      Body                  the Grease Pencil object
        Body  (2 shapes)    fill and outline
FX-Shadow                   folder
  Shadow                    folder, Multiply
    Shadow                  the delivered layer, with its object and shape inside
Background                  folder
  Background                the delivered layer
    Background              the Grease Pencil object, with two layers
      Sky                   folder for the Sky layer, holding its shape
      Ground                folder for the Ground layer, holding its shape
```

What to notice:

- Folders come from Collections and layers come from View Layers. Head is a layer inside the Head folder because the Head View Layer renders the Head Collection.
- Each delivered layer is a group of editable shapes. Inside it, Grease Pencil objects and their layers keep their names, so you can find every shape you drew. See [Vectors, text and fonts](https://github.com/SimonHeggie/HandOff/wiki/Vectors-text-and-fonts).
- The blend tags became real blend modes and are gone from the names. A folder holding one blended layer carries the blend itself, which looks the same. See [Blend modes](https://github.com/SimonHeggie/HandOff/wiki/Blend-modes).
- **FX** appears twice, as FX-Glow and FX-Shadow, because Head and Body sit between Glow and Shadow. HandOff keeps your layer order and splits the folder rather than move layers. See [Layers, folders and order](https://github.com/SimonHeggie/HandOff/wiki/Layers-folders-and-order).

<a id="next"></a>

## Next steps

- Add more outputs to the same node: an [SVG](https://github.com/SimonHeggie/HandOff/wiki/SVG), an [OCA](https://github.com/SimonHeggie/HandOff/wiki/OCA) or a [BLEND project](https://github.com/SimonHeggie/HandOff/wiki/BLEND-projects). One render writes them all.
- Press `Ctrl`+`F12` to export the whole frame range as an animation. See [Animation and frame reuse](https://github.com/SimonHeggie/HandOff/wiki/Animation-and-frame-reuse).
- Changed a setting after rendering? Use [Re-Export](https://github.com/SimonHeggie/HandOff/wiki/Re-Export-and-the-cache) instead of rendering again.
