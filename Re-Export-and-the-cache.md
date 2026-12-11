# Re-Export and the cache

HandOff keeps each render in a job folder. Re-Export rebuilds your files from it, so changing names, tags or output settings never needs a new render.

![Diagram: a render fills a job folder, which builds the outputs. After changing settings, Re-Export builds the outputs again from the same job folder.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/diagrams/reexport.png)

*Re-Export goes back to the job folder instead of rendering again.*

<a id="re-export"></a>

## Re-Export

![The HandOff panel with the Cache section open, showing Format Override, Capture in Job Folder, Job Folder, Re-Export, Clear Cache and Clear all.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/screens/panel-cache.png)

*The Cache section, at the bottom of the panel.*

1. Change what you need: output options, formats, input names, Collection names or tags.
2. Open **Cache** at the bottom of the panel.
3. **Job Folder** is filled in with the latest render automatically. To go back to an older render, pick its job folder instead.
4. Click **Re-Export**.

HandOff rebuilds each enabled output that changed or did not finish last time. Outputs already written with the same settings are left as they are. If an output needs something the saved render does not have, for example a precision that was not captured, it is skipped and the status says why.

One three-frame Hatshepsut capture supplied eight exports: a layered PSD still, an animated PSD, an SVG, an OCA package and all four [Blender setups](https://github.com/SimonHeggie/HandOff/wiki/BLEND-projects#setups). The [same three poses](https://github.com/SimonHeggie/HandOff/wiki/Animation-and-frame-reuse#render-animation) appear across the examples in this manual.

<a id="render-again"></a>

## When you need a new render

Re-Export reuses the pixels that were rendered. Render again when the artwork itself changed: poses, drawings, lighting, materials, camera, or frames you did not render before. Re-Export cannot create pixels that were never rendered.

<a id="memory"></a>

## Waiting for memory

Building large outputs needs memory. If too little is free, HandOff waits for a while before starting. If there is still not enough, the status says the export is held. Your render is safe in the job folder: close other apps or projects, then click Re-Export.

<a id="cache-controls"></a>

## Cache controls

| Control | Default | What it does |
| --- | --- | --- |
| **Format Override** | On | Lets HandOff switch the File Output to the precision it needs while rendering. |
| **Capture in Job Folder** | Off | Writes the File Output's own images into HandOff's job folder instead of its directory. |
| **Job Folder** | Latest render | The saved render to rebuild from. Each render fills this in with its own job folder. |
| **Re-Export** | (button) | Builds every enabled output again from the job folder, without rendering. |
| **Clear Cache** | (button) | Deletes older job folders. The selected one is kept unless Clear all is on. |
| **Clear all** | Off | Clear Cache also deletes the selected job folder. |

<a id="location"></a>

## Where renders are kept

Each render gets its own job folder in your user cache folder:

- Linux: `~/.cache/asset-parts/jobs`
- Windows: `%LOCALAPPDATA%\asset-parts\jobs`
- macOS: `~/Library/Caches/asset-parts/jobs`

<a id="clearing"></a>

## Clearing old renders

Job folders can be large. **Clear Cache** deletes older job folders and keeps the selected one; turn on **Clear all** to delete that too. An export in progress is never deleted. Your delivered files are never touched.
