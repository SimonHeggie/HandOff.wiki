# Spine naming reference

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/tags-spine.html). Keep edits in the source manual; this wiki copy is generated automatically.

Choose a chapter[Your first export](https://github.com/SimonHeggie/HandOff/wiki/Getting-started)[Choose a format](https://github.com/SimonHeggie/HandOff/wiki/Choose-a-format)[Collections and layers](https://github.com/SimonHeggie/HandOff/wiki/Collection-hierarchy)[Export directives](https://github.com/SimonHeggie/HandOff/wiki/Group-and-export-directives)[Layer blend modes](https://github.com/SimonHeggie/HandOff/wiki/EXR-suffixes-and-blending)[Animation (.OCA)](https://github.com/SimonHeggie/HandOff/wiki/OCA-export)[Vector artwork (.SVG)](https://github.com/SimonHeggie/HandOff/wiki/SVG-and-vector-artwork)[Deliver fonts](https://github.com/SimonHeggie/HandOff/wiki/Fonts)[Retry and troubleshooting](https://github.com/SimonHeggie/HandOff/wiki/Recovery-and-troubleshooting)[PSD/PSB colour and precision](https://github.com/SimonHeggie/HandOff/wiki/PSD-and-PSB-colour)[Naming compatibility](https://github.com/SimonHeggie/HandOff/wiki/Tag-compatibility)[Spine naming reference](https://github.com/SimonHeggie/HandOff/wiki/Spine-directives)[Photoshop Generator names](https://github.com/SimonHeggie/HandOff/wiki/Photoshop-Generator)[OpenEXR channels](https://github.com/SimonHeggie/HandOff/wiki/OpenEXR-channels)[Sources and credits](https://github.com/SimonHeggie/HandOff/wiki/Sources-and-credits)
<a id="spine-tags"></a>

## Spine naming compatibility

Optional reference for another application. HandOff does not export a Spine skeletal rig.

The bracketed tokens in this section are interpreted by the Spine PSD importer. HandOff applies the corresponding conversion only when the destination selects Spine compatibility.

<a id="tag-slot"></a>

### Slot assignment

Assign attachments to named Spine slots. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | native | `[slot]` | Closest ancestor slot applies. |
| **Photoshop Generator** | none | - | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

**Blender authoring:** `.slot:name`

<a id="tag-bone"></a>

### Bone assignment

Create or assign Spine bones. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | native | `[bone]` | Bone positioned using first visible layer center. |
| **Photoshop Generator** | none | - | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

**Blender authoring:** `.bone:name`

<a id="tag-skin"></a>

### Skin / placeholder assignment

Create Spine skin placeholders. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | native | `[skin]` | Closest skin defines skin name; ancestor tags affect folders. |
| **Photoshop Generator** | none | - | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

**Blender authoring:** `.skin:name`

<a id="tag-mesh"></a>

### Mesh attachment

Create/link mesh attachment in Spine. Scope: layer.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | native | `[mesh]` | Documentation restricts these to layers or merged groups. |
| **Photoshop Generator** | none | - | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

**Blender authoring:** `.mesh:name`

<a id="tag-attachment-path"></a>

### Spine attachment image path

Override attachment image path independently from layer name. Scope: layer,merged-group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | native | `[path:name]` | Slash at start makes path absolute relative to image root; different from Generator asset path. |
| **Photoshop Generator** | none | - | Generator paths are full output filename specifications, with file extensions. |
| **OCA / Krita** | metadata | - | OCA stores the frame image path in metadata. |

<a id="tag-trim"></a>

### Trim whitespace / canvas / mask

Control trimming of exported attachments. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | native | `[trim]` | Spine switches whitespace removal, canvas size, or mask trim. |
| **Photoshop Generator** | none | - | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | No standard direct trim flag; preprocessing would be required. |

<a id="tag-padding"></a>

### Attachment padding

Add padding pixels for imported attachment. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | native | `[pad:number]` | Spine PSD importer-specific padding. |
| **Photoshop Generator** | none | - | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

<a id="tag-rotation"></a>

### Attachment inverse rotation

Rotate extracted attachment inversely for atlas use. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | native | `[rotate:degrees]` | Spine attachment inverse rotation. |
| **Photoshop Generator** | none | - | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

<a id="tag-origin"></a>

### Spine origin marker

Use layer center as origin and do not export marker image. Scope: layer.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | native | `[origin]` | Spine layer origin marker; guides are another way to set origin. |
| **Photoshop Generator** | none | - | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

<a id="tag-overlay"></a>

### Spine overlay mask

Clipping-like overlay for underlying layers. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | native | `[overlay]` | Spine overlay behavior; not a general PSD clipping mask. |
| **Photoshop Generator** | none | - | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

<a id="tag-child-bones"></a>

### Create bones for group immediate children

Automatically add bone tags to immediate children. Scope: group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | native | `[bones]` | Group auto-tag and suppression. |
| **Photoshop Generator** | none | - | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

<a id="tag-child-slots"></a>

### Create slots for group immediate children

Automatically add slot tags to immediate children. Scope: group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | native | `[slots]` | Group auto-tag and suppression. |
| **Photoshop Generator** | none | - | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |

<a id="tag-group-pattern"></a>

### Pattern rename for name, path, bone and slot

Apply wildcard-based propagation to group child directives. Scope: group.

| Destination | Support | Actual tag / syntax | Notes |
| --- | --- | --- | --- |
| **Spine** | native | `[name:prefix*suffix]` | Suppress with [!name] / [!path] / [!bone] / [!slot]. |
| **Photoshop Generator** | none | - | Do not attempt to transfer Spine wildcard patterns to Generator. |
| **OCA / Krita** | none | - | No direct equivalent; preserve original expression and warn. |
