# Install HandOff

Install the add-on ZIP from the release page, enable it, and restart Blender if you replaced an older version.

<a id="requirements"></a>

## What you need

- Blender 5.3. HandOff is tested on Linux with Blender 5.3.
- The **HandOff-v*version*.zip** file attached to a [release](https://github.com/SimonHeggie/HandOff/releases). Do not use GitHub's "Source code" download: it lacks the image library HandOff needs.

<a id="install-steps"></a>

## Install

1. If an older HandOff is installed, open **Edit > Preferences > Add-ons**, find it, and remove it.
2. Choose **Install from Disk** in the same window and select the ZIP.
3. Tick the checkbox next to **HandOff** to enable it.
4. Restart Blender if you removed an older version.

To check it worked, open the Compositor, select a File Output node and press `N`. The sidebar's **Node** tab now has a **HandOff - Additional Exports** panel.

<a id="manual"></a>

## Open this manual from Blender

The add-on's entry in **Edit > Preferences > Add-ons** has an **Open HandOff User Manual** button. It opens the copy of this manual that came with your installed version, so it always matches your controls. The same manual is on the [project wiki](https://github.com/SimonHeggie/HandOff/wiki).

<a id="remove"></a>

## Remove it

Remove the add-on in Preferences. Files HandOff already wrote stay where they are. Its saved renders (see [Re-Export and the cache](https://github.com/SimonHeggie/HandOff/wiki/Re-Export-and-the-cache)) stay in your cache folder until you clear them.
