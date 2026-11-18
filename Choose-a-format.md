# Choose a format

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/formats.html). Keep edits in the source manual; this wiki copy is generated automatically.

Choose a chapter[Your first export](https://github.com/SimonHeggie/HandOff/wiki/Getting-started)[Choose a format](https://github.com/SimonHeggie/HandOff/wiki/Choose-a-format)[Collections and layers](https://github.com/SimonHeggie/HandOff/wiki/Collection-hierarchy)[Export directives](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives)[Layer blend modes](https://github.com/SimonHeggie/HandOff/wiki/EXR-suffixes-and-blending)[Animation (.OCA)](https://github.com/SimonHeggie/HandOff/wiki/OCA-export)[Vector artwork (.SVG)](https://github.com/SimonHeggie/HandOff/wiki/SVG-and-vector-artwork)[Deliver fonts](https://github.com/SimonHeggie/HandOff/wiki/Fonts)[Retry and troubleshooting](https://github.com/SimonHeggie/HandOff/wiki/Recovery-and-troubleshooting)[PSD/PSB colour and precision](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB-colour)[Naming compatibility](https://github.com/SimonHeggie/HandOff/wiki/Tag-compatibility)[Spine naming reference](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives)[Photoshop Generator names](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator)[OpenEXR channels](https://github.com/SimonHeggie/HandOff/wiki/OpenEXR-channels)[Sources and credits](https://github.com/SimonHeggie/HandOff/wiki/Sources-and-credits)
<a id="formats"></a>

## Choose by what you need to edit

| You need | Choose | What to keep together |
| --- | --- | --- |
| Layered paint or supported native vector/text artwork | **.PSD** | The PSD and any adjacent `.assets` folder. PSD switches to PSB when its limits require it. |
| A large Photoshop document | **.PSB** | The PSB and any `.assets` folder. |
| Layers across animation frames | **.OCA** | The OCA document and every referenced asset folder. |
| Editable supported GP/Curve/Text paths | **.SVG** | The SVG; raster fallbacks are embedded. Font files may still be required for live text. |
| Ordinary images | **.PNG / .TIFF / .JPEG** | The exported image files. JPEG discards transparency. |
| HDR pixels or render passes | **.EXR** | The EXR files; verify how your receiving application interprets the channels. |
| Fonts used by Blender text | **FONTS** | The `.fonts.json` inventory and companion `.fonts` folder. |

**Start with 8-bit output** for normal character artwork. Choose higher precision when you need it, and check the file in your receiving application. A format’s theoretical features are not a promise that HandOff writes all of them.

<a id="layers-or-flat"></a>

## Separate layers or a composite?

**Flatten Image** makes a composite. Leave it off to preserve available layers. **Use Groups** retains the Collection-derived hierarchy where the destination supports it.
