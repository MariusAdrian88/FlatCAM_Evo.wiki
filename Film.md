The Film plugin makes a positive or a negative film for UV exposure of a PCB. **Generate** makes the film and shows it: an SVG film becomes a Film Geometry object, a PDF film becomes a PDF Document object, and a PNG film opens in a preview tab. **Save film** writes the film to a file: SVG, PNG or PDF. The plugin can also add 4 pin marks for the alignment of the film, and an Excellon object with a drill in the center of each mark. Use it to make the film for the photo-resist of the board.

## Where to find it

- Menu: **Plugins** > **Film PCB**.
- Keyboard: **Alt+L**.
- Toolbar: **Film** button in the Plugin toolbar.
- The panel opens in a tab next to **Project** and **Properties**. The tab shows the plugin name.

> **Screenshot placeholder:** `images/Film-1.png` - The Film panel in Advanced mode. Show the Source Object and Box Object combos, the Adjustments frame, the Parameters frame, the Export frame and the Save Film button.

## Quick start

1. Load the Gerber file of the PCB. Load a second object that gives the box (for example, the board outline). See [Importing Files](Importing-Files).
2. Open the plugin with **Alt+L** or the **Film** button.
3. Set **Type** to **Gerber**. Select the PCB object in the object list.
4. Set **Box Type** and select the box object.
5. Set **Polarity**: **Negative** or **Positive**.
6. Set **Film Type**: **SVG**, **PNG** or **PDF**. For PDF, set **Page Orientation** and **Page Size**. For PNG, set **PNG DPI**.
7. Optional (Advanced mode): set **Pin Markers** on and set its fields. See [Pin Markers](#pin-markers-advanced).
8. Click **Generate**. Inspect the film on the canvas, in the Document or in the preview tab.
9. Click **Save film** (the save icon next to **Generate**). Choose the file name.

## Parameters

Values are in mm (or inch in an inch project). A dash (—) means that the value has no stored default.

> **Beginner and Advanced mode:** Use the **Beginner** / **Advanced** button next to the title. Beginner mode hides the **Adjustments** frame and the **Pin Markers** section. When you switch to Beginner, the plugin resets **Scale**, **Skew**, **Mirror** and **Pin Markers** to off, and sets **Scale Stroke** to 0. When you switch to Advanced, these checkboxes take their values from Preferences.

### Source Object

| Parameter | Description | Default |
|---|---|---|
| **Type** (source) | The type of the source object: **Gerber** or **Geometry**. The choice sets which objects the **Source** list shows. | Gerber |
| **Source** (object list) | The object to make the film from. | — |
| **Box Type** | The type of the box object: **Gerber** or **Geometry**. The box is the container for the film. | Gerber |
| **Box Object** | The object that is used as the container (box) for the film. | — |

Film creation does not change the source objects.

> **Screenshot placeholder:** `images/Film-2.png` - The Source Object frame with the Type radio set to Geometry.

### Adjustments (Advanced)

These fields compensate the print distortion of the film. Use them when the printed film is bigger or smaller than the board, or when it is skewed.

| Parameter | Description | Default |
|---|---|---|
| **Scale** (checkbox) | Turns the scale on. A value above 1 (for Factor) makes the film bigger. A value below 1 makes it smaller. | Off |
| **Type** (Scale) | **Length**: the value is a length that is added to the size of the object (X val adds to the width, Y val adds to the height). **Factor**: the value is a ratio. The neutral value is 0 for Length and 1 for Factor. | Length |
| **X val** (Scale) | The X scale value. Shown with **Scale**. | 0.0 |
| **Y val** (Scale) | The Y scale value. Shown with **Scale**. | 0.0 |
| **Reference** (Scale) | The fixed point of the scale. **Center**, **Bottom Left**, **Top Left**, **Bottom Right** or **Top right**. | Bottom Left |
| **Skew** (checkbox) | Turns the skew on. A positive value skews to the right. A negative value skews to the left. | Off |
| **Type** (Skew) | **Length**: the value is a distance. **Angle**: the value is an angle in degrees. **Factor**: the value is a ratio between the size that should be and the size that is. | Length |
| **X val** (Skew) | The X skew value. | 0.0 |
| **Y val** (Skew) | The Y skew value. | 0.0 |
| **Reference** (Skew) | The fixed point of the skew: **Center** or **Bottom Left**. | Bottom Left |
| **Mirror** (checkbox) | Turns the mirror on. | Off |
| **Axis** (Mirror) | **X**: the geometry is mirrored across the X axis (the Y values flip). **Y**: the geometry is mirrored across the Y axis (the X values flip). **Both**: both axes. Shown with **Mirror**. | X |

> **Screenshot placeholder:** `images/Film-3.png` - The Adjustments frame with Scale and Skew on and their Type combos open.

### Parameters

| Parameter | Description | Default |
|---|---|---|
| **Convex Shape** | Makes a convex shape around the entire PCB. When off, the shape is a rectangle. | Off |
| **Rounded** | The resulting geometry has rounded corners. | Off |
| **Scale Stroke** | Scales the stroke width of each feature in the SVG file. The line around each feature becomes thicker or thinner. Fine features are affected more. Beginner mode resets it to 0. | 0.0 |
| **Polarity** | **Positive**: a black film with the features in black. **Negative**: a film with the features in clear (white) and the surroundings in black. | Negative |
| **Border** (Negative only) | A border around the object. It makes a thick black bar around the print. Use it when the box and the source are the same object, so the outline is easier to see. Shown only for **Negative**. | 1.0 |
| **Punch drill holes** (Positive only) | Makes holes in the pads of the positive film. This helps the manual drilling. Shown only for **Positive**. | Off |
| **Source** (Punch) | The source of the holes. **Excellon**: the centers of the holes of an Excellon object. The Excellon object is chosen in the list that appears. **Pad center**: the centers of the pads. Only a Gerber object has pads. | —  |
| **Punch Size** (Pad center) | The size of the hole in the pad. Shown with **Pad center**. | — |

> **Screenshot placeholder:** `images/Film-4.png` - The Parameters frame with Polarity set to Positive and Punch drill holes on, showing the Source and Punch Size fields.

### Pin Markers (Advanced)

The **Pin Markers** title is a checkbox. Set it on to show its fields. The plugin adds 4 alignment marks outside the box. Each mark is a ring with a cross. Use the marks to align the film on the board, for example with centering pins in the holes of the marks.

| Parameter | Description | Default |
|---|---|---|
| **Pin Markers** (checkbox) | Adds 4 alignment marks (a ring with a cross) outside the box. Shown only in Advanced mode. | Off (`tools_film_markers_cb`) |
| **Margin** | The distance from the bounds of the box to the centers of the marks. | 1.0 (`tools_film_markers_margin`) |
| **Location** | **TB** (Top-Bottom): 2 marks above the box and 2 marks below it. **LR** (Left-Right): 2 marks on the left side and 2 marks on the right side. | TB (`tools_film_markers_location`) |
| **Thickness** | The thickness of the ring. The cross lines have half of this thickness. Must be greater than zero. | 0.15 (`tools_film_markers_thickness`) |
| **Diameter** | The inner diameter of the ring. The thickness is not included, so a pin of this diameter goes through the ring. Must be greater than zero. | 0.8 (`tools_film_markers_diameter`) |
| **Excellon** | Also makes an Excellon object with a drill of the **Diameter** in the center of each mark. | Off (`tools_film_markers_excellon`) |

The defaults are in Preferences > Plugins > Film Plugin. See [Preferences Plugins](Preferences-Plugins#film-plugin).

> **Screenshot placeholder:** `images/Film-6.png` - The Pin Markers section in Advanced mode with the checkbox on, showing Margin, Location, Thickness, Diameter and Excellon, and a film on the canvas with the 4 marks above and below the board.

### Export

| Parameter | Description | Default |
|---|---|---|
| **Film Type** | The file format. **SVG**: a vector file. **PNG**: a raster image with **PNG DPI**. **PDF**: a document with a page size. | SVG |
| **Page Orientation** (PDF only) | **Portrait** or **Landscape**. | Portrait |
| **Page Size** (PDF only) | The page size. **Bounds**: no fixed page size, so the PDF follows the size of the film. The other choices are ISO 216 sizes (A0 to A10, B0 to B10, C0 to C10) and the US sizes LETTER, LEGAL, ELEVENSEVENTEEN, JUNIOR_LEGAL, HALF_LETTER, GOV_LETTER, GOV_LEGAL and LEDGER. | A4 |
| **PNG DPI** (PNG only) | The resolution of the PNG file. 300 DPI is the usual print resolution. Change it to scale the PNG file. | 300 |
| **Generate** | Makes the film and shows it, without a file. **SVG** makes a Film Geometry object (`<source>_film`). **PDF** makes a PDF Document object (`<source>_film`). **PNG** opens a preview tab. Generate again for the same source: the plugin updates the object in place. Generate for another source: the plugin makes a new object, named after that source. With **Pin Markers** and **Excellon** on, it also makes the Excellon object of the drills. The film and the drills are 1 Undo step. | — |
| **Save film** (save icon) | Saves the generated film to a file. A file dialog asks for the name. It does not generate the film again. If the settings changed, or if there is no film yet, it generates the film first. | — |
| **Reset Tool** | Sets the parameters of the plugin back to the defaults. | — |

> **Screenshot placeholder:** `images/Film-5.png` - The Export frame with Film Type set to PDF, showing the Page Orientation and Page Size fields.

## Advanced

### Positive and negative film

- **Positive**: the features are black on a clear film.
- **Negative**: the film is black around the features. Use the **Border** field to add a thick black bar around the print.
- **Punch drill holes** works only for a positive film. The plugin removes the Excellon holes or the pad centers from the film, so that the holes are clear.

### Scale and skew order

The plugin applies the transforms in this order: scale, then skew, then mirror. Scale uses its own **Reference** point, and skew uses its own **Reference** point. Mirror uses the center of the film. All transforms are made about the bounds of the film (the first geometry), not about each shape.

### Pin marks

- **Position.** The plugin places the marks from the bounding box of the **Box Object**, before the transforms. With **TB**, 2 centers are **Margin** above the top edge and 2 centers are **Margin** below the bottom edge, at the X of the left edge and of the right edge. With **LR**, 2 centers are **Margin** to the left of the left edge and 2 centers are **Margin** to the right of the right edge, at the Y of the bottom edge and of the top edge.
- **Transforms.** **Scale**, **Skew** and **Mirror** move the marks and the drills together with the film. The drill diameter is always the **Diameter** value: **Scale** does not change it.
- **Film area.** The marks are outside the box. When they are outside the box plus the border, the film area becomes larger to include them.
- **Color.** The marks are always in the film color (positive), for SVG, PNG and PDF. On a negative film, each mark is in a clear disc, so that it does not touch the black area.
- **Excellon object.** With **Excellon** on, **Generate** makes an Excellon object named `<source>_film_markers`, with one tool of the **Diameter** and a drill at the center of each mark, after all the transforms. Generate again for the same source: the plugin updates this object in place. Another source, or a deleted object: the plugin makes a new one. If the drills fail, the film stays and a message shows the error ("Pin marker drills failed").
- **Units.** The fields are in the project units. The plugin converts them to the units of the source object.

### PDF with a fixed page size

On a fixed page (all **Page Size** values except **Bounds**), the film follows the coordinates of the object. The plugin puts the film on the page at the X, Y of the lower left corner of the box. An object with negative coordinates goes off the page. Use **Bounds**, or move the object to positive coordinates first (see [Move](Move)).

> **Note:** If the page cuts a pin mark, the plugin still makes the film, and then shows this warning in the status bar: "The page cuts one or more pin marks. Use a larger page, the other orientation, a smaller margin or the 'Bounds' page size."

When you see this warning:

1. Select a larger **Page Size**, or the other **Page Orientation**.
2. Or make the **Margin** of the pin markers smaller.
3. Or select **Page Size** = **Bounds**: the page then follows the size of the film, marks included.
4. Click **Generate** again. Make sure that the warning does not come back.

If the artwork is fully outside the page, the plugin does not make the film. The message is: "The artwork has to intersect the selected page size in order to be visible. For 'Bounds' page size, it has to intersect the box plus border."

### Limits

- **Pin Markers** needs a **Thickness** and a **Diameter** greater than zero. Otherwise the plugin does not make the film.
- **Pad center** works only for a Gerber source. The plugin shows a warning and sets **Source** to **Excellon** for a Geometry source.
- **PNG DPI** must be above zero. Otherwise the plugin does not make the film.
- **Film creation** needs a source object and a box object. Without them, the plugin shows a message and does nothing.

## See also

- [Gerber Object](Gerber-Object) - the source of most films.
- [Geometry Object](Geometry-Object) - a possible source and box.
- [Excellon Object](Excellon-Object) - the source of the punch holes, and the object of the pin mark drills.
- [Drilling](Drilling) - drill the holes of the pin mark Excellon object.
- [Document Object](Document-Object) - the object of a generated PDF film.
- [Preferences Plugins](Preferences-Plugins#film-plugin) - the Film defaults, also the Pin Markers.
- [Exporting Files](Exporting-Files) - other export formats.
- [Panelize](Panelize) - make a panel before the film, so that the film covers all copies.
- [Punch Gerber](Punch-Gerber) - punch holes in the Gerber data itself.
- [Preferences Gerber](Preferences-Gerber) - the Gerber defaults.
- [Keyboard Shortcuts](Keyboard-Shortcuts) - all shortcut keys.
