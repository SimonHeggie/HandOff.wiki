# Collections and layers

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/groups.html). Keep edits in the source manual; this wiki copy is generated automatically.

Choose a chapter[Your first export](https://github.com/SimonHeggie/HandOff/wiki/Getting-started)[Choose a format](https://github.com/SimonHeggie/HandOff/wiki/Choose-a-format)[Collections and layers](https://github.com/SimonHeggie/HandOff/wiki/Collection-hierarchy)[Export directives](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives)[Layer blend modes](https://github.com/SimonHeggie/HandOff/wiki/EXR-suffixes-and-blending)[Animation (.OCA)](https://github.com/SimonHeggie/HandOff/wiki/OCA-export)[Vector artwork (.SVG)](https://github.com/SimonHeggie/HandOff/wiki/SVG-and-vector-artwork)[Deliver fonts](https://github.com/SimonHeggie/HandOff/wiki/Fonts)[Retry and troubleshooting](https://github.com/SimonHeggie/HandOff/wiki/Recovery-and-troubleshooting)[PSD/PSB colour and precision](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB-colour)[Naming compatibility](https://github.com/SimonHeggie/HandOff/wiki/Tag-compatibility)[Spine naming reference](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives)[Photoshop Generator names](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator)[OpenEXR channels](https://github.com/SimonHeggie/HandOff/wiki/OpenEXR-channels)[Sources and credits](https://github.com/SimonHeggie/HandOff/wiki/Sources-and-credits)
<a id="collection-groups"></a>

## Collections become document folders

File Output inputs select the artwork and its stack order. Source Collections supply folder names and colour labels. HandOff traces the connected source; renaming a socket alone does not change which Blender objects it renders.

![Hatshepsut artwork pieces alongside their Collection-derived folders and paint layers.](https://raw.githubusercontent.com/SimonHeggie/HandOff/main/handoff/manual/images/collection-layers.png)

Actual Hatshepsut assets, arranged to show the difference between a folder and a paint layer.

1. Organise the source objects into Collections.
2. Connect each desired artwork image to the File Output node.
3. Enable **Use Groups** on the destination.
4. Use **Check Export Status** to inspect the proposed hierarchy.

**Expected result:** the exported document contains the retained Collection folders and their artwork. A group and its child paint layer may legitimately share a name.

Repeated groups and ambiguous sources

Interleaved compositor inputs can split a Collection into separate group runs to retain paint order. HandOff uses a relevant child name when a repeated folder needs distinguishing. An input covering several Collections can remain at the root rather than being assigned by guesswork.

<a id="collection-colours"></a>

## Colour labels are organisational

Paint layers follow their owning Collection. An explicitly untagged Collection stops ancestor colour inheritance. SVG highlights use white for untagged content; PSD uses its native Grey label. The receiving application decides which labels it displays, especially for groups. A missing Krita group swatch alone does not prove that the PSD metadata is absent.

To merge, remove or hide selected exported containers, use the [export directives](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives).
