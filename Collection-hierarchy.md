# Collections and layers

> Synced from the [HandOff offline manual](https://github.com/SimonHeggie/HandOff/blob/main/handoff/manual/groups.html). Keep edits in the source manual; this wiki copy is generated automatically.

<a id="collection-groups"></a>

## Collection hierarchy

HandOff uses Blender Collection ancestry to organise grouped exports. File Output socket order determines the final layer order. A Collection can appear in separate group instances when other artwork falls between its outputs.

When repeated groups need distinguishing names, HandOff uses a relevant child Collection or exported layer name. Original Collection names are preserved wherever the result remains unambiguous. Group and paint layers may share the same name.

PSD and PSB group colour labels follow Blender Collection colour tags. Paint layers follow their owning Collection label. An explicitly untagged Collection stops ancestor colour inheritance, including ancestors removed by `.ungroup`. SVG displays untagged highlights as white; PSD maps them to its native Grey label. The receiving PSD editor controls the brightness of that swatch. Colour labels affect document organisation only.

An output covering several Collections can remain at the document root. Check Export Status prints source Collection paths and a preview of the output hierarchy in the Blender terminal.
