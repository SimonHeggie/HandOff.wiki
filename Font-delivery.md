# Deliver fonts

<a id="fonts"></a>

## Send the actual font files

1. Add a **FONTS** destination and choose its Directory.
2. If a font is missing, enable **Find Missing Font Files** and select its Font Search Folder.
3. Run the export and deliver the manifest together with its companion folder.

```
Character.fonts.json
Character.fonts/
  recovered-font-file.otf
```

**The JSON is an inventory, not the font.** It records which fonts were found or missing and where the delivered files live. The companion folder holds recoverable font files. Blender’s built-in Bfont can be delivered in its original form and, when its recorded source matches, as the bundled OpenType companion.

Live SVG or PSD text may need the same font installed in the receiving editor. HandOff cannot reconstruct an unavailable font from its name alone. Check the font’s redistribution terms before sending its files.
