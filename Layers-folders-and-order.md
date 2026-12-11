# Layers, folders and order

Input order sets the layer order. Collections set the folders. Names come from the inputs, with tags removed.

![Diagram: Collections in the Outliner, File Output inputs in order, and the resulting PSD folders and layers.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/diagrams/layers-map.png)

*How the example scene's Collections and inputs become PSD folders and layers.*

<a id="order"></a>

## Order

The File Output node's inputs, top to bottom, are the delivered layers from top to bottom. To move a layer up or down, move its input in the node's **Layers** list in the sidebar. HandOff never reorders layers.

<a id="names"></a>

## Names

Each layer takes the name of its File Output input. Sync Inputs names inputs after their View Layers, so in practice a layer is named after its View Layer. Tags such as `.multiply` or `.ref` are removed from the delivered name. See [Naming tags](https://github.com/SimonHeggie/HandOff/wiki/Naming-tags).

Renaming an input only changes the delivered name. Which artwork the input contains depends on what is connected to it.

<a id="folders"></a>

## Folders

With **Use Groups** on, each layer goes inside folders named after the Collections its View Layer renders, from the outermost Collection inward. In the example, the Head View Layer renders the Head Collection inside Character, so the layer goes in `Character / Head`.

- A View Layer that renders Collections from several branches stays at the top level, because there is no single folder it belongs in.
- To choose a folder yourself, put a path in the input name: `Character/Arm` puts the layer Arm in a folder named Character, whatever the Collections are.
- With **Use Groups** off, every layer sits at the top level.

<a id="split-folders"></a>

### Why a folder can appear twice

A folder can only hold layers that are next to each other. If another layer sits between two members of the same Collection, HandOff closes the folder and opens a second one with the same Collection, rather than move your layers. Repeated folders get the name of the Collection inside them that tells them apart, as in the example's `FX-Glow` and `FX-Shadow`.

To get one folder instead, move the inputs so the Collection's layers are next to each other.

<a id="same-names"></a>

### A folder and a layer with the same name

The Head layer inside the Head folder is expected: the folder comes from the Collection and the layer from the View Layer, and both are called Head. Rename either one if you prefer different names.

<a id="colours"></a>

## Colour labels

Collection colour tags (right-click a Collection, **Set Color Tag**) become colour labels in PSD and highlights in SVG. A layer takes the label of the nearest coloured Collection above it, even if that folder is removed with `.ungroup`. Apps differ in which labels they show, especially on folders.

![Screenshot of a layered Hatshepsut PSD, with the portrait on the left and folders, blue and gold labels, and the Shine Overlay group visible in the Layers panel.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/showcase/hatshepsut-psd-layers.webp)

*In this production PSD, the forearms and sceptres have separate folders and colour labels. The Shine group carries the Overlay blend mode.*

<a id="more"></a>

## More control

- Merge a folder into one layer, remove a folder but keep its contents, or leave artwork out: [Naming tags](https://github.com/SimonHeggie/HandOff/wiki/Naming-tags).
- Make a separate layer per Grease Pencil layer: [Vectors, text and fonts](https://github.com/SimonHeggie/HandOff/wiki/Vectors-text-and-fonts#gp-layers).
