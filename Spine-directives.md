# Spine naming reference

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/tags-spine.html). Keep edits in the source manual; this wiki copy is generated automatically.

<a id="spine-tags"></a>

## Spine directives

The bracketed tokens in this section are interpreted by the Spine PSD importer. HandOff applies the corresponding conversion only when the destination selects Spine compatibility.

<a id="tag-slot"></a>

### Slot assignment

Assign attachments to named Spine slots. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | native | `[slot]` | `[slot:{name}]` | layer/group-name | Closest ancestor slot applies. |
| **Photoshop Generator** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

**Blender authoring:** `.slot:name`

<a id="tag-bone"></a>

### Bone assignment

Create or assign Spine bones. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | native | `[bone]` | `[bone:{name}]` | layer/group-name | Bone positioned using first visible layer center. |
| **Photoshop Generator** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

**Blender authoring:** `.bone:name`

<a id="tag-skin"></a>

### Skin / placeholder assignment

Create Spine skin placeholders. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | native | `[skin]` | `[skin:{name}]` | layer/group-name | Closest skin defines skin name; ancestor tags affect folders. |
| **Photoshop Generator** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

**Blender authoring:** `.skin:name`

<a id="tag-mesh"></a>

### Mesh attachment

Create/link mesh attachment in Spine. Scope: layer.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | native | `[mesh]` | `[mesh:{name}]` | layer-name | Documentation restricts these to layers or merged groups. |
| **Photoshop Generator** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

**Blender authoring:** `.mesh:name`

<a id="tag-attachment-path"></a>

### Spine attachment image path

Override attachment image path independently from layer name. Scope: layer,merged-group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | native | `[path:name]` | `[path:{name}]` | layer-name | Slash at start makes path absolute relative to image root; different from Generator asset path. |
| **Photoshop Generator** | none | - | - | generator filename | Generator paths are full output filename specifications, with file extensions. |
| **OCA / Krita** | metadata | - | - | OCA JSON | OCA stores the frame image path in metadata. |

<a id="tag-trim"></a>

### Trim whitespace / canvas / mask

Control trimming of exported attachments. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | native | `[trim]` | `[trim:{mode}]` | layer/group-name | Spine switches whitespace removal, canvas size, or mask trim. |
| **Photoshop Generator** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | - | none | No standard direct trim flag; preprocessing would be required. |

<a id="tag-padding"></a>

### Attachment padding

Add padding pixels for imported attachment. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | native | `[pad:number]` | `[pad:{number}]` | layer/group-name | Spine PSD importer-specific padding. |
| **Photoshop Generator** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-rotation"></a>

### Attachment inverse rotation

Rotate extracted attachment inversely for atlas use. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | native | `[rotate:degrees]` | `[rotate:{degrees}]` | layer/group-name | Spine attachment inverse rotation. |
| **Photoshop Generator** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-origin"></a>

### Spine origin marker

Use layer center as origin and do not export marker image. Scope: layer.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | native | `[origin]` | `[origin]` | layer-name | Spine layer origin marker; guides are another way to set origin. |
| **Photoshop Generator** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-overlay"></a>

### Spine overlay mask

Clipping-like overlay for underlying layers. Scope: layer,group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | native | `[overlay]` | `[overlay]` | layer/group-name | Spine overlay behavior; not a general PSD clipping mask. |
| **Photoshop Generator** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-child-bones"></a>

### Create bones for group immediate children

Automatically add bone tags to immediate children. Scope: group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | native | `[bones]` | `[bones]` | group-name | Group auto-tag and suppression. |
| **Photoshop Generator** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-child-slots"></a>

### Create slots for group immediate children

Automatically add slot tags to immediate children. Scope: group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | native | `[slots]` | `[slots]` | group-name | Group auto-tag and suppression. |
| **Photoshop Generator** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |

<a id="tag-group-pattern"></a>

### Pattern rename for name, path, bone and slot

Apply wildcard-based propagation to group child directives. Scope: group.

| Destination | Support | Actual tag / syntax | Emission template | Representation | Notes |
| --- | --- | --- | --- | --- | --- |
| **Spine** | native | `[name:prefix*suffix]` | `[name:{pattern}]` | group-name | Suppress with [!name] / [!path] / [!bone] / [!slot]. |
| **Photoshop Generator** | none | - | - | none | Do not attempt to transfer Spine wildcard patterns to Generator. |
| **OCA / Krita** | none | - | - | none | No direct equivalent; preserve original expression and warn. |
