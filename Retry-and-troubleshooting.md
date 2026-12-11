# Retry and troubleshooting

<a id="retry"></a>

## Changed export settings? Try the cache first

1. Open **Cache**.
2. Select the retained **Job Folder** for the render you want.
3. Change the supported output settings, names or Collection tags.
4. Choose **Re-Export** and wait for conversion.

**Expected result:** a new deliverable from the retained render, without rerendering the scene. Compatible vector sources may be refreshed where the writer supports it.

<a id="render-again"></a>

## Render again when the source changed

Changed pose, lighting, geometry, source pixels or an uncaptured animation frame requires a new render. Retry does not manufacture missing cache images.

<a id="problems"></a>

## Find the next useful action

| What you see | What to check next |
| --- | --- |
| Exporting assets… | Conversion follows rendering. Check the selected output path and wait for a completion status. |
| Export failed / partial | Expand Diagnostics and read the first relevant error. Keep the retained job and conversion log. |
| Pillow/dependency unavailable | Install the complete platform-compatible HandOff ZIP. Restart Blender; do not substitute the GitHub source archive. |
| An OCA asset is missing after moving it | Move the entire project and preserve the relative asset directories. |
| Artwork is flattened unexpectedly | Turn off Flatten Image; check whether a source Collection has .merge. |
| A vector remains pixels | Check the camera, Film Transparent, Rasterise Grease Pencil, and unsupported compositor/material effects. |
| A group label looks different in Krita | Check the actual exported metadata and another reader before changing Collection tags. |

<a id="internal-properties"></a>

## Internal node properties

HandOff stores internal `_handoff_*` metadata for source synchronisation and persistent output identity. These records are not export controls. Manage sources using Sync and inspect issues using Check Export Status.

<a id="cache"></a>

<details>
<summary>Clear Cache safely</summary>

**Clear Cache** removes older retained jobs but preserves the selected job. **Clear all** includes the selected job. Active jobs are protected. Finished deliverables outside the cache are unaffected.

</details>

<a id="capture-format"></a>

## Capture format and managed media

**Format Override** lets HandOff prepare compatible capture formats. **Capture in Job Folder** can route qualifying native File Output images into the managed capture. Review the chosen Job Folder before cleaning it. Keep the retained source files if you plan to Re-Export.

On Linux, publication supervises one destination worker at a time. If available host memory is low, Re-Export can wait for the same admission reserve with Blender open. When the wait ends without enough free memory, the status says publication is held. Your render is kept: close other applications or projects to free memory, then choose Re-Export. No new render is needed. An explicitly separate-process job has its own startup requirements.

Matching BLEND destinations can reuse verified crop and encode work from the same attempt. BLEND and PSD destinations with matching inputs share frame selection decisions. After each render is handed to conversion, HandOff releases its own unused memory and records the process memory in the job's lifecycle log; artist data and the Render Result are kept. PNG artwork uses compact cached derivatives where supported. A compatible GP derivative can supply a preview without a new source render. Re-Export preserves the captured pixels and applies supported output changes.
