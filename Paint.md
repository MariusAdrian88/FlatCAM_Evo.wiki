Paint creates a Geometry object with toolpaths that cover only the copper pattern. The tool fills the polygons of the copper, so the copper is removed inside the area you choose. Use it to paint the copper of a PCB or a shape that has no copper outside the traces.

## Where to find it

- **Plugins** menu: select **Paint** (shortcut **Alt+P**).
- **Plugin Toolbar**: click **Paint**.
- The plugin panel opens in a new tab of the side panel. The tab shows the plugin name. Select an object in the Project tab, or choose it in the **Source Object** combo box.

> **Screenshot placeholder:** `images/Paint-1.png` - the whole Paint panel, with the Tools Table, the parameters of one tool and the Common Parameters visible.

## Quick start

1. Select the object in the **Source Object** combo box. Set **Type** to **Geometry** or **Gerber**.
2. Enter a cut width in **Tool Dia**, then click **Search and Add**.
3. Select the tool row. Set **Overlap** and **Offset** for this tool.
4. In **Selection**, choose **All** to paint the whole object, or **Polygon Selection** to pick polygons.
5. Click **Preview**. The area to paint appears on the canvas.
6. Click **Generate Geometry**. A new Geometry object appears in the Project tab.
7. Mill the result with [Milling](Milling).

> **Screenshot placeholder:** `images/Paint-2.png` - the Selection combo set to Polygon Selection, with polygons picked on the canvas.

## Parameters

### Source Object

| Parameter | Description | Default |
|---|---|---|
| **Type** (radio) | The type of the object to paint: **Geometry** or **Gerber**. It sets the kind of objects in the **Source Object** combo box. | — |
| **Source Object** (combo box) | The object to paint. | - |
| **Selected objects** | When checked, every Geometry and Gerber object selected in the Project tab is painted with the same tools. Each result is a new object. Not used by **Polygon Selection**, which paints the object in the combo box. | Off |

### Tools Table

The table holds the tools that the algorithm uses. The columns are described in [Tool table columns](#tool-table-columns).

| Parameter | Description | Default |
|---|---|---|
| **Tools Table** | The tool pool. Only the tools in this table are used. | - |
| **Tool order** (combo box) | The order in which the tools are used. **Default**: the order of the table. **Forward**: from the smallest to the biggest diameter. **Reverse**: from the biggest to the smallest diameter. | **Reverse** |
| **Tool Dia** | The diameter of a new tool. Used by **Search and Add** and **Pick from DB**. | 0.1 (`tools_paint_newdia`) |
| **Search and Add** | Adds a tool with the diameter of **Tool Dia**. A background search in the [Tools Database](Tools-Database) looks for a matching tool. If nothing is found, a default tool is added. | - |
| **Pick from DB** | Opens the [Tools Database](Tools-Database) and adds the tool you select. The tool keeps the **ATC Tool** number of the database tool. This plugin has no **ATC Tool** field: the number goes to the Geometry object and shows in [Milling](Milling). A new diameter in the table, or a tool shape of another group (flat C1 to C4, ball, V, laser), sets it to 0. See [Automatic Tool Changer](Automatic-Tool-Changer). | - |
| Delete (trash icon) | Deletes the selected tools in the table. Select a row first. | - |

### Parameters for the selected tool

These controls hold the values of the selected tool. Each tool keeps its own set of values.

| Parameter | Description | Default |
|---|---|---|
| **Overlap** | How much (percentage) of the tool width each pass overlaps the previous pass. Lower values are faster. Higher values give more paths and a slower job. Raise it if areas are not painted. | 20 % |
| **Offset** | The distance by which the tool keeps away from the edges of the polygon to be painted. | 0.0 |
| **Method** (combo box) | The algorithm for painting. See the choices below. | **Standard** |
| **Connect** | When checked, the lines between the resulting segments are drawn to reduce tool lifts. | On |
| **Contour** | When checked, the tool cuts around the perimeter of the polygon to trim rough edges. | On |
| **Direction** (radio) | The cut direction of the painting passes: **None**, **Climb** or **Conv**. Climb is the wall on the right of the tool, with an M3 spindle. See [Direction](#direction). | **None** (`tools_paint_clear_milling`) |
| **Final paint** | After painting, the next smallest selected tool with this option on paints the reachable gaps. It may overlap previous passes. It keeps the whole tool inside the selected boundary and margins. | Off |
| **Apply parameters to all tools** (button) | Copies the values in the form to all the tools in the table. | - |

**Method** choices:

- **Standard**: a fixed step inwards from the outline of the polygon.
- **Seed**: an outward painting from a seed point.
- **Lines**: parallel lines.
- **Laser_lines**: lines that follow the traces. Only for Gerber objects. The choice is disabled in the combo box.
- **Combo**: tries **Lines** first. If it fails, it tries **Seed**, then **Standard**.
- **Crosshatch**: two families of parallel lines, at 90 degrees from each other. The **Angle** field sets the direction of the first family. It is shown only for this method.

### Common Parameters

These values apply to all the tools.

| Parameter | Description | Default |
|---|---|---|
| **Rest Machining** | When checked, the copper is processed from the biggest selected tool. What the tool cannot paint goes to the next bigger tool. The **Tool order** is then set to **Reverse** and cannot be changed. While it is on, the rest **Offset** below replaces the **Offset** of the tool. | Off |
| **Offset** (rest machining) | The offset used while **Rest Machining** is on. It replaces the **Offset** of the tool. | 0.0 |
| **Selection** (combo box) | The area to paint. **All**: the whole object is painted after the click on **Generate Geometry**. **Polygon Selection**: click the polygons to add or remove. **Area Selection**: draw the area on the canvas. **Reference Object**: the area of another object. | **All** |
| **Type** (combo box, for **Reference Object**) | The type of the reference: **Gerber**, **Excellon** or **Geometry**. | **Gerber** |
| Reference object combo box | The object whose area is painted. Shown for **Reference Object**. | - |
| **Shape** (for **Area Selection**) | **Square**: a rectangle. **Polygon**: a polygon drawn with clicks. | **Square** |
| **Check validity** | When checked, the tool diameters are checked against the smallest gap between the copper features of a Gerber source object. The run stops if no selected tool fits. It only warns if some tools are too big. | Off |

In **Polygon Selection**, left click adds or removes a polygon. Right click or Enter starts the painting. Escape cancels. Hold CTRL or SHIFT to add several areas in **Area Selection**.

### Exclusion areas

The Paint panel has the same **Exclusion areas** section as [Non-Copper Clearing](Non-Copper-Clearing). The cutter never enters an exclusion zone. The zones belong to the source object, not to the plugin: they are saved with the project, move with the object, and the Geometry object that the job makes keeps a copy of them. See [Non-Copper Clearing](Non-Copper-Clearing) for the full rules. With **All selected objects** (not in **Polygon Selection**), **Add area** and **Delete all** act on every selected object.

| Parameter | Description | Default |
|---|---|---|
| **Use exclusion areas** | When checked, the exclusion zones of the source object are removed from the area to paint, for **Generate Geometry** and **Preview**. The cutter keeps its radius away from the zones, so no path touches a zone. | Off |
| **Shape** (radio) | The shape used to draw an exclusion zone: **Square** or **Polygon**. | - |
| **Zones** | The number of exclusion zones of the selected object. A read-only count. | 0 |
| **Add area** | Draws exclusion zones on the canvas and adds them to the selected object. Left click to draw. Right click or Escape to finish. | - |
| **Delete all** | Removes all the exclusion zones of the selected object. | - |

> **Screenshot placeholder:** `images/Paint-3.png` - the **Exclusion areas** section of the Paint panel, with a zone drawn on the canvas.

### Buttons

| Parameter | Description | Default |
|---|---|---|
| **Preview** | Draws the area that would be painted on the canvas. Nothing is created. For **Polygon Selection** and **Area Selection**, the polygons or zones of the last **Generate Geometry** are used. | - |
| **Generate Geometry** | Creates the Geometry object that paints the polygons. | - |
| **Reset Tool** | Resets the parameters of the selected tool. | - |

## Advanced

### Tool table columns

The Tools Table works the same way in [Isolation Routing](Isolation-Routing), [Non-Copper Clearing](Non-Copper-Clearing) and this plugin. This plugin has three columns:

| Column | Meaning |
|---|---|
| **#** | The tool number. With the order **Reverse**, the algorithm starts with the biggest diameter. Only the tools that create painting geometry stay in the result. |
| **Diameter** | The cut width in the material, in mm, or inch in an inch project. |
| **Shape** | The shape of the tool, as a combo box in each row: **C1**, **C2**, **C3**, **C4**, **B**, **V** or **L**. |

Shape codes:

- **C1** to **C4**: a circular tool with 1 to 4 flutes.
- **B**: a ball tip milling tool.
- **V**: a V-shape milling tool.
- **L**: a laser.

Choosing **V** in the table sets the tool type to **Iso**. Other shapes set the tool type to **Rough**.

### V-shape tools

The **Tool Dia** tooltip says that the diameter of a V tool is calculated from the tip values. The Paint form has no V-tip fields. Enter the diameter of a V tool directly in **Tool Dia**. For the V-tip preferences, see [Preferences Plugins](Preferences-Plugins).

### Rest Machining

With **Rest Machining**, each tool paints only what the bigger tool did not reach. Use it with several tools of different sizes. The tool order is forced to **Reverse**.

### Direction

**Direction** sets the cut direction of the painting passes. **None** keeps the direction of the algorithm. **Climb** cuts with the wall on the right of the tool, for a spindle that turns clockwise (M3). **Conv** (conventional) is the opposite: the wall is on the left. Note these points:

- **Lines** and **Crosshatch** scan lines are not oriented. Only their contour and gap rings follow the direction. **Laser_lines** is not oriented.
- With a direction, the G-code keeps the path direction. A multi-depth open path is not reversed between the depths. The tool retracts at the end of the path, goes back to the start, and plunges again.
- Rings around the outer boundary of the area turn counter-clockwise for **Climb**. Rings around islands and holes turn clockwise. **Conv** is the opposite.
- The Tcl option is `-clear_milling`.

### Final paint

**Final paint** paints gaps that the normal passes did not reach. It uses the next smallest tool that has a free area left. It may overlap the earlier passes. The cutter stays inside the free area. The border is cut first when **Connect** of the tool is off.

### The incomplete warning

After the last tool, the plugin checks the stock that is left. If it holds a disc of 10 % of the diameter of the last tool, the plugin shows "Some areas were not cleared with these tools." The result is still created. A corner residue of a round tool gives no warning. After a final paint, only the message of the final paint shows.

### Gerber and laser lines

**Laser_lines** works only for Gerber sources. For a Geometry source, the method falls back to **Standard**.

### Beginner Mode

Beginner Mode hides these controls: the **Add from DB** section, **Rest Machining**, **Check validity**, and **Apply parameters to all tools**. Switching to Beginner Mode sets **Rest Machining** and **Check validity** to off, and removes the table context menu. The level button is at the top of the panel, and the permanent setting is in [Preferences](Preferences-Overview).

### Tcl

The Tcl command is `paint`. It uses only its own arguments and the Paint preferences. It uses the exclusion zones stored on the object only with `-use_zones 1`; without it, a script gives the same paths as before the zones existed. The polygons of `-exclude` always apply, for that run only, and the object does not change. The options `-exclude <object name>` and `-clear_milling none|climb|conv` are available. See [Tcl Command Reference](Tcl-Command-Reference).

## See also

- [Non-Copper Clearing](Non-Copper-Clearing) - clears the copper outside the traces.
- [Isolation Routing](Isolation-Routing) - cuts the isolation around the traces.
- [Follow](Follow) - cuts along the centre line of the traces.
- [Cutout](Cutout) - cuts out the PCB outline.
- [Tools Database](Tools-Database) - the tools for **Search and Add** and **Pick from DB**.
- [Geometry Object](Geometry-Object) - the output object.
- [Milling](Milling) - turns the Geometry into G-Code.
- [Preprocessors](Preprocessors) - the G-Code formats for the machine.
- [Keyboard Shortcuts](Keyboard-Shortcuts)
