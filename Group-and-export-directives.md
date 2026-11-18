# Export directives

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/tags-operations.html). Keep edits in the source manual; this wiki copy is generated automatically.

Choose a chapter[Your first export](https://github.com/SimonHeggie/HandOff/wiki/Getting-started)[Choose a format](https://github.com/SimonHeggie/HandOff/wiki/Choose-a-format)[Collections and layers](https://github.com/SimonHeggie/HandOff/wiki/Collection-hierarchy)[Export directives](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives)[Layer blend modes](https://github.com/SimonHeggie/HandOff/wiki/EXR-suffixes-and-blending)[Animation (.OCA)](https://github.com/SimonHeggie/HandOff/wiki/OCA-export)[Vector artwork (.SVG)](https://github.com/SimonHeggie/HandOff/wiki/SVG-and-vector-artwork)[Deliver fonts](https://github.com/SimonHeggie/HandOff/wiki/Fonts)[Retry and troubleshooting](https://github.com/SimonHeggie/HandOff/wiki/Recovery-and-troubleshooting)[PSD/PSB colour and precision](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB-colour)[Naming compatibility](https://github.com/SimonHeggie/HandOff/wiki/Tag-compatibility)[Spine naming reference](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives)[Photoshop Generator names](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator)[OpenEXR channels](https://github.com/SimonHeggie/HandOff/wiki/OpenEXR-channels)[Sources and credits](https://github.com/SimonHeggie/HandOff/wiki/Sources-and-credits)
<a id="operations"></a>

## Group and export directives

HandOff reads the supported Collection and output-name directives when assembling the export. The detailed entries below show how the same functions are represented in Spine, Photoshop Generator and OCA.

A Collection with `.merge` is rasterised to one paint layer. The exported paint layer takes the Collection name with the suffix removed. Child outputs are composited in their File Output order.

```
Artwork.merge
  Base
  Details

Export: Artwork (paint layer)
```

`.ungroup` removes a Collection container and promotes its children to the next retained ancestor. `.ignore` omits its subtree. `.ref` keeps reference artwork hidden in PSD and marked as reference in OCA.

Do not use `.merge` and `.ungroup` together on the same Collection. A merge applies to a consecutive group run, preserving the overall layer order. Merging layers with backdrop-dependent blends may change the composite.

<a id="tag-exclude"></a>

### Ignore / omit on export

Do not include a layer or group in the target export. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | native | `[ignore]` | Spine import ignores target and descendants. |
| **Photoshop Generator** | none | - | Generator has no standalone ignore directive. An ordinary layer name without asset filename will not itself trigger an asset. |
| **OCA / Krita** | native | `_ignore_` | Krita exporter excludes the layer; native OCA writer omits it. |

**Blender authoring:** `.ignore`

**Caution:** Spine [ignore] can preserve a visible PSD reference, whereas excluding a layer from the PSD removes it completely.

<a id="tag-reference"></a>

### Reference / guide artwork

Keep for the artist but mark non-rendering/non-exporting downstream. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | approximation | `[ignore]` | Spine has no reference tag; [ignore] stops importer from creating an attachment. |
| **Photoshop Generator** | none | - | No Generator reference directive; keep a normal hidden layer without a Generator filename. |
| **OCA / Krita** | native | `_reference_` | Krita OCA exporter marks a reference; native OCA layer.reference=true. |

**Blender authoring:** `.ref`

**Caution:** Reference artwork can remain available as a guide. Spine [ignore] omits it on import, while OCA marks it as reference content.

<a id="tag-merge"></a>

### Merge a group into one paint layer

HandOff rasterizes a tagged Blender Collection into one PSD/OCA pixel layer. Its name comes from the group, with .merge removed. Multiple child render layers are composited in their stack order. Scope: group,layer.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | partial | `[merge]` | Spine [merge] asks its importer to flatten an existing PSD group. HandOff .merge is applied during PSD creation, resulting in one paint layer. |
| **Photoshop Generator** | approximation | - | Generator flattens a group only into a generated asset file; it does not change the PSD layer hierarchy. |
| **OCA / Krita** | native | `_merge_` | Krita OCA export can flatten tagged groups. HandOff writes already merged pixels in native OCA. |

**Blender authoring:** `.merge`

**Caution:** HandOff merges cached pixels without changing Blender geometry. Mixed group blend modes can look different after flattening when they depend on backdrop artwork outside the group. Test complex compositing before delivery.

<a id="tag-group"></a>

### Preserve layer hierarchy

Keep authored parent/child grouping. Scope: group.

| Destination | Support | Notes |
| --- | --- | --- |
| **Spine** | metadata | Spine [folder] controls the attachment output directory. PSD groups retain their own hierarchy. |
| **Photoshop Generator** | metadata | Generator can use any group for compositing but does not use arbitrary folder names as paths. |
| **OCA / Krita** | metadata | Native OCA expresses groups structurally; no naming tag required. |

**Blender authoring:** `.ungroup`

**Caution:** Group membership must preserve original draw order; noncontiguous hierarchy needs split group instances.

<a id="tag-hidden"></a>

### Hidden / initial visibility

Preserve artwork but open it hidden. Scope: layer,group.

| Destination | Support | Notes |
| --- | --- | --- |
| **Spine** | metadata | Spine can optionally ignore hidden layers on import. |
| **Photoshop Generator** | metadata | Photoshop Generator follows the normal layer visibility settings when producing assets. |
| **OCA / Krita** | metadata | No OCA name tag needed. |

**Blender authoring:** `.hidden`

<a id="tag-folder"></a>

### Asset image subfolder

Place extracted image assets within a directory structure. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | native | `[folder]` | Spine attachment output paths and hierarchy. |
| **Photoshop Generator** | partial | `icons/Icon.png` | Generator creates subfolder paths only as part of an asset filename. |
| **OCA / Krita** | metadata | - | Folder structure from group and layer metadata; not a name directive. |

**Blender authoring:** `.folder`

**Caution:** Grouping folders can organise artwork without creating an asset output directory.
