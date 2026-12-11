# PSD and PSB stills and animation

<a id="psd-export"></a>

## Layered stills and Video Timeline

Add a PSD or PSB output. With **Still Frame** enabled, choose a captured frame for a layered still. For an animation, leave Still Frame and **Flatten Image** off and render the frame range. **Use Groups** keeps Collection folders where supported.

<a id="psd-timeline"></a>

## Drawings and timing

Video Groups retain logical layer names. PSD drawing clips in a multi-drawing track use zero-based five-digit names such as `ForeArm_L_00000`. Single held drawings and still layers keep their logical names. Clip names identify instances. Compatible repetitions can share physical artwork. Held opacity keys and hidden references are retained separately from the clip timing.

The playhead starts at the first exported frame. Duration, work area and frame step follow the exported range and timing. The receiving editor controls Timeline zoom, ruler units and canvas framing. See [Frame Selection](https://github.com/SimonHeggie/HandOff/wiki/Cut-out-artwork#frame-selection) for thresholds and artwork reuse.

<a id="psd-color"></a>

## Precision, colour and editable vector sources

Video Timeline uses 8-bit or 16-bit display-referred artwork and an embedded ICC profile. A layered still can also use 32-bit linear HDR when supported by its source. PSD and PSB share colour and blend handling. Blend appearance can vary by application and by the artwork underneath a layer.

Supported gradient artwork can use an SVG Smart Object. By default the SVG source is embedded in the PSD, so no folder is needed beside it. Enable **Save SVG Files** to also save each SVG in the Assets Folder. Enable **Link Vector Files** to link each Smart Object to its SVG file instead of embedding it; keep the Assets Folder beside the PSD. Saved and linked files go in subfolders named after your Collections (blend and export tags removed, `.ungroup` skipped), for example `Hatshepsut.assets/FX/Shine/Glow.svg`. Linked Smart Objects use Photoshop's external link record. PhotoCraft shows the stored preview and does not open the linked file; linking has not been tested in Photoshop itself. A source that cannot be embedded is always saved, and the export says so. Its saved preview uses straight alpha. A viewer may display the saved preview or redraw the SVG when editing or relinking. Keep the original native render for features that require Blender shading or ramp interpolation. See [Vector artwork](https://github.com/SimonHeggie/HandOff/wiki/SVG-and-vector-artwork) and [Layer blend modes](https://github.com/SimonHeggie/HandOff/wiki/EXR-suffixes-and-blending).

A Grease Pencil layer's blend reaches everything drawn before it in the same View Layer, as in Blender, so a blended Grease Pencil object is a Pass Through group. A Grease Pencil object with one drawing layer is written as the object itself, carrying that layer's blend and opacity, without a group named after the layer (Blender names converted drawings "Converted Layer"). Enable **Keep Single GP Layer Groups** to keep those groups.

<a id="psd-reader-compatibility"></a>

## Receiving applications

Photopea was tested interactively with the three-frame timing and enabled drawing layers. Direct Photoshop compatibility is unverified. The tested Krita and PhotoCraft importers show multiple drawings together because they do not interpret Video Timeline intervals. Use a Still Frame PSD for layered still artwork. For animation in Krita, use OCA, which is the recommended animated interchange format for Krita. Native KRA export is not currently implemented or scheduled.

Read the [Krita PSD documentation](https://docs.krita.org/en/general_concepts/file_formats/file_psd.html) and the [PhotoCraft Timeline import issue](https://github.com/storytold/photocraft/issues/4114) for application-specific context.
