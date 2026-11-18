# PSD/PSB colour and precision

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/psd.html). Keep edits in the source manual; this wiki copy is generated automatically.

Choose a chapter[Your first export](https://github.com/SimonHeggie/HandOff/wiki/Getting-started)[Choose a format](https://github.com/SimonHeggie/HandOff/wiki/Choose-a-format)[Collections and layers](https://github.com/SimonHeggie/HandOff/wiki/Collection-hierarchy)[Export directives](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives)[Layer blend modes](https://github.com/SimonHeggie/HandOff/wiki/EXR-suffixes-and-blending)[Animation (.OCA)](https://github.com/SimonHeggie/HandOff/wiki/OCA-export)[Vector artwork (.SVG)](https://github.com/SimonHeggie/HandOff/wiki/SVG-and-vector-artwork)[Deliver fonts](https://github.com/SimonHeggie/HandOff/wiki/Fonts)[Retry and troubleshooting](https://github.com/SimonHeggie/HandOff/wiki/Recovery-and-troubleshooting)[PSD/PSB colour and precision](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB-colour)[Naming compatibility](https://github.com/SimonHeggie/HandOff/wiki/Tag-compatibility)[Spine naming reference](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives)[Photoshop Generator names](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator)[OpenEXR channels](https://github.com/SimonHeggie/HandOff/wiki/OpenEXR-channels)[Sources and credits](https://github.com/SimonHeggie/HandOff/wiki/Sources-and-credits)
<a id="psd-color"></a>

## PSD and PSB colour handling

For 8-bit and 16-bit display-referred PSD/PSB exports, HandOff embeds the PNG source ICC profile when present and otherwise assigns sRGB. The 16-bit path preserves the PNG channel values during transfer.

32-bit exports preserve scene-linear HDR pixels. The standard Blender Rec.709 working space uses a corresponding linear RGB ICC profile. When a custom OCIO override is detected, the writer reports this and leaves the profile unassigned.

PSD and PSB support group and paint-layer colour labels. HandOff reads Collection colour tags and applies the nearest supported Photoshop label colour. Editor support for displaying those labels varies.
