# Layer blend modes

<a id="suffixes"></a>

## Layer blend modes

HandOff accepts dot suffixes on authored names, including blend modes such as `.add` and `.multiply`. They use a dot-separated naming pattern familiar from OpenEXR channels. Their behaviour is defined by HandOff.

HandOff interprets recognised dot suffixes on authored output names. A suffix can specify a blend mode or an export operation. It is removed from the displayed layer name after the instruction is applied.

```
Highlight.add -> Highlight (Add)
Shadow.multiply -> Shadow (Multiply)
```

Folders pass through: each layer keeps its own blend mode, so overlapping Add or Multiply layers in one folder still combine with each other. When a folder holds a single blended layer, the folder takes that blend and the layer becomes Normal inside it. The picture is the same either way.

OpenEXR commonly uses dot-separated channel identifiers such as `Layer.R`. HandOff's dot suffixes are authoring directives defined by HandOff; OpenEXR channel names have separate semantics.

<a id="blend-rules"></a>

### Blend-mode authoring and conversion

<a id="tag-blend"></a>

### Layer / group blend mode

Preserve blending behaviour where known to be compatible. Scope: layer,group.

| Destination | Support | Notes |
| --- | --- | --- |
| **Spine** | metadata | Spine only recognises these four imported modes. |
| **Photoshop Generator** | metadata | No name tag; asset generation renders composite. |
| **OCA / Krita** | metadata | See canonical blending table; OCA uses Krita semantics. |

**Blender authoring:** `.normal`

**Caution:** Unrecognised modes produce warnings. Check the appearance of nested blend groups after export.

<a id="blend-common"></a>

### Blend-mode compatibility reference

**The table below lists the modes this writer maps.** The larger cross-application table is a reference, not a list of modes HandOff writes. Check the target document and conversion notices.

The main table is read from HandOff’s actual writer mappings. The optional reference compares OCA, Krita and Photoshop names. Blend-mode calculations and colour handling can vary between applications.

<a id="vse-multiply"></a>

### VSE-only temporary Multiply substitution

Blender’s VSE Multiply can remove artwork in lower channels. HandOff sets the native strip to Darken and retains the authored Multiply mode for other formats. Darken can change the overlap and lose foreground over transparency. See [Blender issue #160912](https://projects.blender.org/blender/blender/issues/160912) and [proposed fix #162854](https://projects.blender.org/blender/blender/pulls/162854).

<a id="add-light"></a>

### Add-mode layers and added light

Blender renders added light over a transparent background as colour with no alpha, which a PNG or PSD layer cannot store on its own. This happens for a View Layer whose drawn Grease Pencil layers all use the Add blend, and for a View Layer name ending in `.add`. HandOff captures that light over black, then stores it with alpha taken from its brightness.

The View Layer name sets how the layer blends in the exported file. Add between Grease Pencil layers only builds the drawing inside its View Layer, so `Shine.overlay` is exported as Overlay. Without a blend name, Add light is exported as Add: Linear Dodge (Add) in PSD, `add` in OCA and Add in Blend Baked. Scene Contents and OpenEXR keep the original light.

**Caution:** 8-bit and 16-bit PNG, PSD and OCA files store display values from 0 to 1. Light brighter than the view transform can show is clipped there. Use OpenEXR or Scene Contents to keep values above 1.0.

| Blend | OCA output | PSD/PSB output |
| --- | --- | --- |
| Normal | `normal` | Normal |
| Multiply | `multiply` | Multiply |
| Screen | `screen` | Screen |
| Add | `add` | Linear Dodge |
| Overlay | `overlay` | Overlay |
| Darken | `darken` | Darken |
| Lighten | `lighten` | Lighten |

<a id="blend-extended"></a>

<details>
<summary>Additional blend modes (111)</summary>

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
| `erase` | `erase` | - |
| `inverse_subtract` | `inverse_subtract` | - |
| `subtract` | `subtract` | `Subtract` |
| `darker_color` | `darker color` | `Darker Color` |
| `easy_burn` | `easy burn` | - |
| `fog_darken` | `fog_darken_ifs_illusions` | - |
| `gamma_dark` | `gamma_dark` | - |
| `linear_burn` | `linear_burn` | `Linear Burn` |
| `shade` | `shade_ifs_illusions` | - |
| `converse` | `converse` | - |
| `and` | `and` | - |
| `implication` | `implication` | - |
| `nand` | `nand` | - |
| `nor` | `nor` | - |
| `not_converse` | `not_converse` | - |
| `not_implication` | `not_implication` | - |
| `or` | `or` | - |
| `xnor` | `xnor` | - |
| `xor` | `xor` | - |
| `dissolve` | `dissolve` | `Dissolve` |
| `increase_luminosity` | `inc_luminosity` | - |
| `increase_saturation` | `inc_saturation` | - |
| `decrease_luminosity` | `dec_luminosity` | - |
| `decrease_saturation` | `dec_saturation` | - |
| `divisive_modulo` | `divisive_modulo` | - |
| `allanon` | `allanon` | - |
| `alpha_darken` | `alphadarken` | - |
| `stencil_alpha` | `destination-in` | - |
| `hard_overlay` | `hard overlay` | - |
| `interpolation` | `interpolation` | - |
| `double_interpolation` | `interpolation 2x` | - |
| `hard_mix` | `hard mix` | - |
| `hard_mix_photoshop` | `hard_mix_photoshop` | `Hard Mix` |
| `parallel` | `parallel` | - |
| `penumbra_a` | `penumbra a` | - |
| `penumbra_b` | `penumbra a` | - |
| `penumbra_c` | `penumbra a` | - |
| `penumbra_d` | `penumbra a` | - |
| `greater` | `greater` | - |
| `geometric_mean` | `geometric_mean` | - |
| `additive_subtractive` | `additive_subtractive` | - |
| `negation` | `negation` | - |
| `arc_tangent` | `arc_tangent` | - |
| `equivalence` | `equivalence` | - |
| `freeze_reflect` | `freeze_reflect` | - |
| `freeze` | `freeze` | - |
| `glow_heat` | `glow_heat` | - |
| `heat` | `heat` | - |
| `heat_glow` | `heat_glow` | - |
| `heat_glow_freeze_reflect` | `heat_glow_freeze_reflect_hybrid` | - |
| `glow` | `glow` | - |
| `reflect_freeze` | `reflect_freeze` | - |
| `reflect` | `reflect` | - |
| `increase_intensity` | `inc_intensity` | - |
| `increase_saturation_hsi` | `inc_saturation_hsi` | - |
| `color_hsi` | `color_hsi` | - |
| `decrease_intensity` | `dec_intensity` | - |
| `decrease_saturation_hsi` | `dec_saturation_hsi` | - |
| `intensity` | `intensity` | - |
| `saturation_hsi` | `saturation_hsi` | - |
| `hue_hsi` | `hue_hsi` | - |
| `increase_lightness` | `inc_lightness` | - |
| `increase_saturation_hsl` | `inc_saturation_hsl` | - |
| `color_hsl` | `color_hsl` | - |
| `decrease_lightness` | `dec_lightness` | - |
| `decrease_saturation_hsl` | `dec_saturation_hsl` | - |
| `lightness` | `lightness` | - |
| `saturation_hsl` | `saturation_hsl` | - |
| `hue_hsl` | `hue_hsl` | - |
| `increase_saturation_hsv` | `inc_saturation_hsv` | - |
| `increase_value` | `inc_value` | - |
| `color_hsv` | `color_hsv` | - |
| `decrease_saturation_hsv` | `dec_saturation_hsv` | - |
| `decrease_value` | `dec_value` | - |
| `saturation_hsv` | `saturation_hsv` | - |
| `value` | `value` | - |
| `lighter_color` | `lighter color` | `Lighter Color` |
| `easy_dodge` | `easy dodge` | - |
| `flat_light` | `flat_light` | - |
| `fog_lighten` | `fog_lighten_ifs_illusions` | - |
| `linear_light` | `linear light` | `Linear Light` |
| `gamma_illumination` | `gamma_illumination` | - |
| `luminosity_sai` | `luminosity_sai` | - |
| `gamma_light` | `gamma_light` | - |
| `pin_light` | `pin_light` | `Pin Light` |
| `vivid_light` | `vivid_light` | `Vivid Light` |
| `pnorm_a` | `pnorm_a` | - |
| `pnorm_b` | `pnorm_b` | - |
| `soft_light_ifs` | `soft_light_ifs_illusions` | - |
| `soft_light_pegtop_delphi` | `soft_light_pegtop_delphi` | - |
| `super_light` | `super_light` | - |
| `tint` | `tint_ifs_illusions` | - |

</details>
