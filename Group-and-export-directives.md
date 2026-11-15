# Group and export directives

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/tags-operations.html). Keep edits in the source manual; this wiki copy is generated automatically.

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

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | native | `[ignore]` | `[ignore]` | layer-name | Spine import ignores target and descendants. |
| **Photoshop Generator** | none | - | - | none | Generator has no standalone ignore directive. An ordinary layer name without asset filename will not itself trigger an asset. |
| **OCA / Krita** | native | `_ignore_` | `_ignore_` | Krita layer-name / OCA writer | Krita exporter excludes the layer; native OCA writer omits it. |

**Blender authoring:** `.ignore`

**Caution:** Spine [ignore] can preserve a visible PSD reference, whereas excluding a layer from the PSD removes it completely.

<a id="tag-reference"></a>

### Reference / guide artwork

Keep for the artist but mark non-rendering/non-exporting downstream. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | approximation | `[ignore]` | `[ignore]` | layer-name + metadata | Spine has no reference tag; [ignore] stops importer from creating an attachment. |
| **Photoshop Generator** | none | - | - | none | No Generator reference directive; keep a normal hidden layer without a Generator filename. |
| **OCA / Krita** | native | `_reference_` | `_reference_` | Krita layer-name / OCA JSON | Krita OCA exporter marks a reference; native OCA layer.reference=true. |

**Blender authoring:** `.ref`

**Caution:** Reference artwork can remain available as a guide. Spine [ignore] omits it on import, while OCA marks it as reference content.

<a id="tag-merge"></a>

### Merge a group into one paint layer

HandOff rasterizes a tagged Blender Collection into one PSD/OCA pixel layer. Its name comes from the group, with .merge removed. Multiple child render layers are composited in their stack order. Scope: group,layer.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | partial | `[merge]` | `[merge]` | group-name | Spine [merge] asks its importer to flatten an existing PSD group. HandOff .merge is applied during PSD creation, resulting in one paint layer. |
| **Photoshop Generator** | approximation | - | - | group asset filename | Generator flattens a group only into a generated asset file; it does not change the PSD layer hierarchy. |
| **OCA / Krita** | native | `_merge_` | `_merge_` | Krita layer-name / OCA preprocessing | Krita OCA export can flatten tagged groups. HandOff writes already merged pixels in native OCA. |

**Blender authoring:** `.merge`

**Caution:** HandOff merges cached pixels without changing Blender geometry. Mixed group blend modes can look different after flattening when they depend on backdrop artwork outside the group. Test complex compositing before delivery.

<a id="tag-group"></a>

### Preserve layer hierarchy

Keep authored parent/child grouping. Scope: group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | metadata | - | - | PSD hierarchy | Spine [folder] controls the attachment output directory. PSD groups retain their own hierarchy. |
| **Photoshop Generator** | metadata | - | - | PSD hierarchy | Generator can use any group for compositing but does not use arbitrary folder names as paths. |
| **OCA / Krita** | metadata | - | - | OCA JSON | Native OCA expresses groups structurally; no naming tag required. |

**Blender authoring:** `.ungroup`

**Caution:** Group membership must preserve original draw order; noncontiguous hierarchy needs split group instances.

<a id="tag-hidden"></a>

### Hidden / initial visibility

Preserve artwork but open it hidden. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | metadata | - | - | PSD metadata | Spine can optionally ignore hidden layers on import. |
| **Photoshop Generator** | metadata | - | - | PSD metadata | Photoshop Generator follows the normal layer visibility settings when producing assets. |
| **OCA / Krita** | metadata | - | - | OCA JSON | No OCA name tag needed. |

**Blender authoring:** `.hidden`

<a id="tag-folder"></a>

### Asset image subfolder

Place extracted image assets within a directory structure. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | native | `[folder]` | `[folder:{name}]` | layer/group-name | Spine attachment output paths and hierarchy. |
| **Photoshop Generator** | partial | `icons/Icon.png` | - | generated asset filename | Generator creates subfolder paths only as part of an asset filename. |
| **OCA / Krita** | metadata | - | - | OCA JSON / folder structure | Folder structure from group and layer metadata; not a name directive. |

**Blender authoring:** `.folder`

**Caution:** Grouping folders can organise artwork without creating an asset output directory.
