# Deliver fonts

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/fonts.html). Keep edits in the source manual; this wiki copy is generated automatically.

Choose a chapter[Your first export](https://github.com/SimonHeggie/HandOff/wiki/Getting-started)[Choose a format](https://github.com/SimonHeggie/HandOff/wiki/Choose-a-format)[Collections and layers](https://github.com/SimonHeggie/HandOff/wiki/Collection-hierarchy)[Export directives](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives)[Layer blend modes](https://github.com/SimonHeggie/HandOff/wiki/EXR-suffixes-and-blending)[Animation (.OCA)](https://github.com/SimonHeggie/HandOff/wiki/OCA-export)[Vector artwork (.SVG)](https://github.com/SimonHeggie/HandOff/wiki/SVG-and-vector-artwork)[Deliver fonts](https://github.com/SimonHeggie/HandOff/wiki/Fonts)[Retry and troubleshooting](https://github.com/SimonHeggie/HandOff/wiki/Recovery-and-troubleshooting)[PSD/PSB colour and precision](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB-colour)[Naming compatibility](https://github.com/SimonHeggie/HandOff/wiki/Tag-compatibility)[Spine naming reference](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives)[Photoshop Generator names](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator)[OpenEXR channels](https://github.com/SimonHeggie/HandOff/wiki/OpenEXR-channels)[Sources and credits](https://github.com/SimonHeggie/HandOff/wiki/Sources-and-credits)
<a id="fonts"></a>

## Send the actual font files

1. Add a **FONTS** destination and choose its Directory.
2. If a font is missing, enable **Find Missing Font Files** and select its Font Search Folder.
3. Run the export and deliver the manifest together with its companion folder.

```
Character.fonts.json
Character.fonts/
  recovered-font-file.otf
```

**The JSON is an inventory, not the font.** It records which fonts were found or missing and where the delivered files live. The companion folder holds recoverable font files. Blender’s built-in Bfont can be delivered in its original form and, when its recorded source matches, as the bundled OpenType companion.

Live SVG or PSD text may need the same font installed in the receiving editor. HandOff cannot reconstruct an unavailable font from its name alone. Check the font’s redistribution terms before sending its files.
