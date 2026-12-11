# Blend modes

Blend modes come from two places: Grease Pencil layer blends inside a View Layer, and a blend tag on the View Layer's name. HandOff delivers both so the file looks the way Blender draws it.

<a id="two-sources"></a>

## Where blend modes come from

1. **Grease Pencil layer blends.** Set on a Grease Pencil layer in Blender (Layer properties, Blend). They work inside their View Layer only.
2. **Blend tags on View Layer names.** `Shadow.multiply` makes the whole delivered Shadow layer Multiply over the layers below it. See [Naming tags](https://github.com/SimonHeggie/HandOff/wiki/Naming-tags#blend-tags) for the list.

<a id="scope"></a>

## How far a blend reaches

![Diagram: inside the Head View Layer, a Multiply Grease Pencil layer affects the layers and objects below it. The boundary between View Layers stops it from reaching the Body View Layer.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/diagrams/blend-scope.png)

*A Grease Pencil layer blend reaches everything below it in the same View Layer, across objects, and stops at the View Layer's edge.*

This matches Blender: a Grease Pencil layer's blend affects everything drawn before it in its View Layer, including other Grease Pencil objects, and nothing in other View Layers. HandOff delivers the same result. Where Grease Pencil stays editable, each blended layer keeps its mode, a Grease Pencil object with blended layers becomes a Pass Through folder so the blend reaches the objects below it, and the View Layer's own folder is closed so the blend goes no further.

To blend a View Layer's result over the View Layers below it, use a blend tag on its name.

<a id="folders"></a>

## Folders

![Diagram: a folder with several layers is Pass Through and each layer keeps its blend. A folder with one blended layer takes the blend and the layer becomes Normal.](https://raw.githubusercontent.com/wiki/SimonHeggie/HandOff/images/diagrams/folder-blend.png)

*Folders pass blends through. A folder with one blended layer carries the blend itself; the picture is the same.*

Folders made from Collections are Pass Through, so each layer keeps its own blend and still blends with everything below the folder. Two Add layers in one folder add to each other and to the artwork underneath, as in Blender.

When a folder holds just one layer with a blend mode, the folder takes the mode and the layer inside becomes Normal. It looks the same, and in the delivered file the folder is the thing you would adjust.

<a id="add-light"></a>

## Add layers and glows

Blender draws Add-blended Grease Pencil over transparency as light with no coverage: colour without alpha. A PNG or PSD layer cannot store that on its own, so HandOff captures such a View Layer over black and stores it with alpha taken from its brightness. This happens when every drawn Grease Pencil layer in the View Layer uses Add, or when the View Layer's name ends in `.add`.

The View Layer's name decides the delivered blend: `Shine.overlay` is delivered as Overlay. Without a blend tag, Add light is delivered as Add (Linear Dodge (Add) in PSD).

**Bright light is clipped in 8-bit and 16-bit files.** PNG, PSD and OCA store values from 0 to 1, so light brighter than the view transform can show is cut off. EXR and BLEND Scene Contents keep values above 1.

<a id="by-format"></a>

## Support by format

| Format | Blend modes |
| --- | --- |
| PSD, PSB | Normal, Multiply, Screen, Linear Dodge (Add), Overlay, Darken, Lighten. Folders are Pass Through. |
| OCA | The same modes, using OCA names (`add`, `multiply` and so on). The OCA Blend control can set any OCA mode. See [OCA](https://github.com/SimonHeggie/HandOff/wiki/OCA#authoring). |
| SVG | SVG has 16 blend modes. Modes it lacks are drawn with the nearest one, chosen by [Target App](https://github.com/SimonHeggie/HandOff/wiki/SVG#target-app), and the original mode is kept in the file. |
| BLEND, Scene Contents | Normal, Add, Multiply, Screen and Hard Light work as in Blender. Overlay is drawn as Hard Light, Darken as Multiply, Lighten as Screen. The export notices list each substitution. |
| BLEND, VSE setups | Multiply strips use Darken for now, because Blender's sequencer Multiply can remove artwork in lower channels ([Blender issue 160912](https://projects.blender.org/blender/blender/issues/160912)). PSD, SVG and OCA from the same render still get Multiply. |
| PNG, TIFF, JPEG, EXR | Images do not store blend modes. |

Blend modes can look slightly different in each app, because apps differ in colour handling. Check important composites in the receiving app. [Names in other apps](#names) lists what each mode is called elsewhere.

<a id="names"></a>

## Names in other apps

The same blend mode can have different names in different apps. This table lines up the names used by OCA, Krita and Photoshop. It is a naming reference: most of these modes are not written by HandOff. The modes HandOff writes are in [Support by format](#by-format) above.

OCA follows Krita's definitions. A matching name in Photoshop does not always mean identical maths, so compare results when it matters. A blank cell means no checked equivalent is recorded, not that none exists.

| OCA | Krita | Photoshop |
| --- | --- | --- |
| `normal` | `normal` | `Normal` |
| `multiply` | `multiply` | `Multiply` |
| `screen` | `screen` | `Screen` |
| `add` | `add` | `Linear Dodge (Add)` |
| `linear_dodge` | `linear_dodge` | `Linear Dodge (Add)` |
| `overlay` | `overlay` | `Overlay` |
| `darken` | `darken` | `Darken` |
| `lighten` | `lighten` | `Lighten` |
| `burn` | `burn` | `Color Burn` |
| `dodge` | `dodge` | `Color Dodge` |
| `soft_light` | `soft_light_svg` | `Soft Light` |
| `hard_light` | `hard_light` | `Hard Light` |
| `difference` | `diff` | `Difference` |
| `exclusion` | `exclusion` | `Exclusion` |
| `color` | `color` | `Color` |
| `luminosity` | `luminize` | `Luminosity` |
| `hue` | `hue` | `Hue` |
| `saturation` | `saturation` | `Saturation` |
| `divide` | `divide` | `Divide` |
| `erase` | `erase` | none |
| `inverse_subtract` | `inverse_subtract` | none |
| `subtract` | `subtract` | `Subtract` |
| `darker_color` | `darker color` | `Darker Color` |
| `easy_burn` | `easy burn` | none |
| `fog_darken` | `fog_darken_ifs_illusions` | none |
| `gamma_dark` | `gamma_dark` | none |
| `linear_burn` | `linear_burn` | `Linear Burn` |
| `shade` | `shade_ifs_illusions` | none |
| `converse` | `converse` | none |
| `and` | `and` | none |
| `implication` | `implication` | none |
| `nand` | `nand` | none |
| `nor` | `nor` | none |
| `not_converse` | `not_converse` | none |
| `not_implication` | `not_implication` | none |
| `or` | `or` | none |
| `xnor` | `xnor` | none |
| `xor` | `xor` | none |
| `dissolve` | `dissolve` | `Dissolve` |
| `increase_luminosity` | `inc_luminosity` | none |
| `increase_saturation` | `inc_saturation` | none |
| `decrease_luminosity` | `dec_luminosity` | none |
| `decrease_saturation` | `dec_saturation` | none |
| `divisive_modulo` | `divisive_modulo` | none |
| `allanon` | `allanon` | none |
| `alpha_darken` | `alphadarken` | none |
| `stencil_alpha` | `destination-in` | none |
| `hard_overlay` | `hard overlay` | none |
| `interpolation` | `interpolation` | none |
| `double_interpolation` | `interpolation 2x` | none |
| `hard_mix` | `hard mix` | none |
| `hard_mix_photoshop` | `hard_mix_photoshop` | `Hard Mix` |
| `parallel` | `parallel` | none |
| `penumbra_a` | `penumbra a` | none |
| `penumbra_b` | `penumbra a` | none |
| `penumbra_c` | `penumbra a` | none |
| `penumbra_d` | `penumbra a` | none |
| `greater` | `greater` | none |
| `geometric_mean` | `geometric_mean` | none |
| `additive_subtractive` | `additive_subtractive` | none |
| `negation` | `negation` | none |
| `arc_tangent` | `arc_tangent` | none |
| `equivalence` | `equivalence` | none |
| `freeze_reflect` | `freeze_reflect` | none |
| `freeze` | `freeze` | none |
| `glow_heat` | `glow_heat` | none |
| `heat` | `heat` | none |
| `heat_glow` | `heat_glow` | none |
| `heat_glow_freeze_reflect` | `heat_glow_freeze_reflect_hybrid` | none |
| `glow` | `glow` | none |
| `reflect_freeze` | `reflect_freeze` | none |
| `reflect` | `reflect` | none |
| `increase_intensity` | `inc_intensity` | none |
| `increase_saturation_hsi` | `inc_saturation_hsi` | none |
| `color_hsi` | `color_hsi` | none |
| `decrease_intensity` | `dec_intensity` | none |
| `decrease_saturation_hsi` | `dec_saturation_hsi` | none |
| `intensity` | `intensity` | none |
| `saturation_hsi` | `saturation_hsi` | none |
| `hue_hsi` | `hue_hsi` | none |
| `increase_lightness` | `inc_lightness` | none |
| `increase_saturation_hsl` | `inc_saturation_hsl` | none |
| `color_hsl` | `color_hsl` | none |
| `decrease_lightness` | `dec_lightness` | none |
| `decrease_saturation_hsl` | `dec_saturation_hsl` | none |
| `lightness` | `lightness` | none |
| `saturation_hsl` | `saturation_hsl` | none |
| `hue_hsl` | `hue_hsl` | none |
| `increase_saturation_hsv` | `inc_saturation_hsv` | none |
| `increase_value` | `inc_value` | none |
| `color_hsv` | `color_hsv` | none |
| `decrease_saturation_hsv` | `dec_saturation_hsv` | none |
| `decrease_value` | `dec_value` | none |
| `saturation_hsv` | `saturation_hsv` | none |
| `value` | `value` | none |
| `lighter_color` | `lighter color` | `Lighter Color` |
| `easy_dodge` | `easy dodge` | none |
| `flat_light` | `flat_light` | none |
| `fog_lighten` | `fog_lighten_ifs_illusions` | none |
| `linear_light` | `linear light` | `Linear Light` |
| `gamma_illumination` | `gamma_illumination` | none |
| `luminosity_sai` | `luminosity_sai` | none |
| `gamma_light` | `gamma_light` | none |
| `pin_light` | `pin_light` | `Pin Light` |
| `vivid_light` | `vivid_light` | `Vivid Light` |
| `pnorm_a` | `pnorm_a` | none |
| `pnorm_b` | `pnorm_b` | none |
| `soft_light_ifs` | `soft_light_ifs_illusions` | none |
| `soft_light_pegtop_delphi` | `soft_light_pegtop_delphi` | none |
| `super_light` | `super_light` | none |
| `tint` | `tint_ifs_illusions` | none |
