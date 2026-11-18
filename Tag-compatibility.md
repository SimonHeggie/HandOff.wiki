# Naming compatibility

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/tags.html). Keep edits in the source manual; this wiki copy is generated automatically.

Choose a chapter[Your first export](https://github.com/SimonHeggie/HandOff/wiki/Getting-started)[Choose a format](https://github.com/SimonHeggie/HandOff/wiki/Choose-a-format)[Collections and layers](https://github.com/SimonHeggie/HandOff/wiki/Collection-hierarchy)[Export directives](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives)[Layer blend modes](https://github.com/SimonHeggie/HandOff/wiki/EXR-suffixes-and-blending)[Animation (.OCA)](https://github.com/SimonHeggie/HandOff/wiki/OCA-export)[Vector artwork (.SVG)](https://github.com/SimonHeggie/HandOff/wiki/SVG-and-vector-artwork)[Deliver fonts](https://github.com/SimonHeggie/HandOff/wiki/Fonts)[Retry and troubleshooting](https://github.com/SimonHeggie/HandOff/wiki/Recovery-and-troubleshooting)[PSD/PSB colour and precision](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB-colour)[Naming compatibility](https://github.com/SimonHeggie/HandOff/wiki/Tag-compatibility)[Spine naming reference](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives)[Photoshop Generator names](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator)[OpenEXR channels](https://github.com/SimonHeggie/HandOff/wiki/OpenEXR-channels)[Sources and credits](https://github.com/SimonHeggie/HandOff/wiki/Sources-and-credits)
<a id="tags"></a>

## Tag compatibility across formats

Functions are ordered by shared workflow purpose. Cells show the authored syntax used by each destination; metadata entries are stored as document properties. A dash indicates that no direct syntax is available.

| Function | Spine PSD | Photoshop Generator | OCA / Krita |
| --- | --- | --- | --- |
| [Ignore / omit on export](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-exclude) | `[ignore]` | - | `_ignore_` |
| [Reference / guide artwork](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-reference) | `[ignore]` (approx.) | - | `_reference_` |
| [Merge a group into one paint layer](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-merge) | `[merge]` | - | `_merge_` |
| [Preserve layer hierarchy](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-group) | metadata | metadata | metadata |
| [Hidden / initial visibility](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-hidden) | metadata | metadata | metadata |
| [Layer / group blend mode](https://github.com/SimonHeggie/HandOff/wiki/EXR-suffixes-and-blending#tag-blend) | metadata | metadata | metadata |
| [Asset image subfolder](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-folder) | `[folder]` | `icons/Icon.png` | metadata |
| [Generate named asset / file format](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator#tag-asset-format) | - | `Icon.png` | - |
| [Multiple assets from a single layer](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator#tag-asset-multiple) | - | `Icon.png,Icon.jpg` | - |
| [Generated asset relative scale](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator#tag-asset-scale) | - | `200% Logo.png` | - |
| [Absolute asset dimensions](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator#tag-asset-dimensions) | - | `100x100 Icon.png` | - |
| [JPEG quality](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator#tag-asset-quality) | - | `Hero.jpg80%` | - |
| [PNG variant](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator#tag-asset-depth) | - | `Icon.png24` | - |
| [Slot assignment](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-slot) | `[slot]` | - | - |
| [Bone assignment](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-bone) | `[bone]` | - | - |
| [Skin / placeholder assignment](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-skin) | `[skin]` | - | - |
| [Mesh attachment](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-mesh) | `[mesh]` | - | - |
| [Spine attachment image path](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-attachment-path) | `[path:name]` | - | metadata |
| [Trim whitespace / canvas / mask](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-trim) | `[trim]` | - | - |
| [Attachment padding](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-padding) | `[pad:number]` | - | - |
| [Attachment inverse rotation](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-rotation) | `[rotate:degrees]` | - | - |
| [Spine origin marker](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-origin) | `[origin]` | - | - |
| [Spine overlay mask](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-overlay) | `[overlay]` | - | - |
| [Create bones for group immediate children](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-child-bones) | `[bones]` | - | - |
| [Create slots for group immediate children](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-child-slots) | `[slots]` | - | - |
| [Pattern rename for name, path, bone and slot](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-group-pattern) | `[name:prefix*suffix]` | - | - |

<a id="token-notes"></a>

### Exact source tokens

HandOff matches recognised tokens from its compatibility registry. Parameterised tokens contain a value field.

<a id="token-index"></a>
Exact recognised tokens

| Authored token | Origin | Function | Scope |
| --- | --- | --- | --- |
| `.ignore` | blender | [exclude](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-exclude) | layer,group |
| `_ignore_` | oca | [exclude](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-exclude) | layer,group |
| `[ignore]` | spine | [exclude](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-exclude) | layer,group |
| `.ref` | blender | [reference](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-reference) | layer,group |
| `.reference` | blender | [reference](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-reference) | layer,group |
| `_reference_` | oca | [reference](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-reference) | layer,group |
| `.merge` | blender | [merge](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-merge) | layer,group |
| `_merge_` | oca | [merge](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-merge) | layer,group |
| `[merge]` | spine | [merge](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-merge) | layer,group |
| `.hidden` | blender | [hidden](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-hidden) | layer,group |
| `.folder` | blender | [folder](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-folder) | layer,group |
| `[folder:{value}]` | spine | [folder](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-folder) | layer,group |
| `[folder]` | spine | [folder](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives#tag-folder) | layer,group |
| `[slot:{value}]` | spine | [slot](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-slot) | layer,group |
| `[slot]` | spine | [slot](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-slot) | layer,group |
| `[bone:{value}]` | spine | [bone](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-bone) | layer,group |
| `[bone]` | spine | [bone](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-bone) | layer,group |
| `[skin:{value}]` | spine | [skin](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-skin) | layer,group |
| `[skin]` | spine | [skin](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-skin) | layer,group |
| `[mesh:{value}]` | spine | [mesh](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-mesh) | layer,group |
| `[mesh]` | spine | [mesh](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-mesh) | layer,group |
| `[path:{value}]` | spine | [attachment-path](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-attachment-path) | layer,group |
| `[trim:{value}]` | spine | [trim](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-trim) | layer,group |
| `[trim]` | spine | [trim](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-trim) | layer,group |
| `[pad:{value}]` | spine | [padding](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-padding) | layer,group |
| `[rotate:{value}]` | spine | [rotation](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-rotation) | layer,group |
| `[origin]` | spine | [origin](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-origin) | layer,group |
| `[overlay]` | spine | [overlay](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-overlay) | layer,group |
| `[!bones]` | spine | [child-bones](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-child-bones) | layer,group |
| `[bones]` | spine | [child-bones](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-child-bones) | layer,group |
| `[!slots]` | spine | [child-slots](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-child-slots) | layer,group |
| `[slots]` | spine | [child-slots](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-child-slots) | layer,group |
| `[!bone]` | spine | [group-pattern](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-group-pattern) | layer,group |
| `[!name]` | spine | [group-pattern](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-group-pattern) | layer,group |
| `[!path]` | spine | [group-pattern](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-group-pattern) | layer,group |
| `[!slot]` | spine | [group-pattern](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-group-pattern) | layer,group |
| `[bone:{value}]` | spine | [group-pattern](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-group-pattern) | layer,group |
| `[name:{value}]` | spine | [group-pattern](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-group-pattern) | layer,group |
| `[path:{value}]` | spine | [group-pattern](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-group-pattern) | layer,group |
| `[slot:{value}]` | spine | [group-pattern](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives#tag-group-pattern) | layer,group |
