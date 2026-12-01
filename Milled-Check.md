Milled Check finds the faults that a milling job leaves in the copper. It reads the executable G-code of one or more Geometry CNCJobs and the source Gerber. It predicts the copper that remains after the milling. Use it before you cut a board.

## Where to find it

- Menu: **Plugins** > **Milled Check**.
- On a CNCJob that you generated from Isolation, Non-Copper Clearing or Paint: use the Milled Check button of the CNCJob.
- Tcl: `milledcheck`. See [Tcl Command Reference](Tcl-Command-Reference#milledcheck).

## Quick start

1. Select the source Gerber in **Gerber**.
2. Select one or more jobs in the **Geometry CNCJobs** list.
3. Check the values in **Parameters**.
4. Select **Check**.
5. Read the **Results** table. Select a row to see its place on the canvas.
6. Select **Make object** to make a Gerber of the findings. Select **Remaining Copper** to make a Gerber of the copper that remains after the milling.

> **Screenshot placeholder:** `images/Milled-Check-1.png` - the Milled Check panel with a results table.

## Parameters

Sources

| Parameter | Description | Default |
|---|---|---|
| **Gerber** | The source Gerber object. | — |
| **Geometry CNCJobs** | The Geometry CNCJobs to inspect. | — |

Parameters

| Parameter | Description | Default | Key |
|---|---|---|---|
| **Margin** | The margin of the check. Units follow the project. | `1.0` | `tools_milledcheck_margin` |
| **Minimum width** | The smallest width of a copper feature that is not a fault. | `0.1` | `tools_milledcheck_min_width` |
| **Sliver area** | The area below which a copper piece is a sliver. | `0.05` | `tools_milledcheck_sliver_area` |
| **Cut tolerance** | The tolerance for the decision that a cut goes through copper. | `0.005` | `tools_milledcheck_cut_tolerance` |
| **Shorts** | Enables the check for shorts. | On | `tools_milledcheck_shorts` |
| **Opens** | Enables the check for opens. | On | `tools_milledcheck_opens` |
| **Cuts** | Enables the check for cuts through copper. | On | `tools_milledcheck_cuts` |
| **Necks** | Enables the check for thin necks. | On | `tools_milledcheck_necks` |
| **Slivers** | Enables the check for slivers. | On | `tools_milledcheck_slivers` |

The length and area values follow the project units. The marker color is `tools_milledcheck_marker_color` (default `#FF0000`). The highlight color of a selected result is `tools_milledcheck_highlight_color` (default `#FFB000`). See [Preferences Plugins](Preferences-Plugins).

Buttons and results

| Control | Description |
|---|---|
| **Check** | Runs the check. |
| **Results** | A summary, the warnings and a table with the columns **#**, **Kind**, **Identities**, **Value**, **X** and **Y**. |
| **Make object** | Makes a Gerber of all findings in the results table. Point and line findings get a visible width. |
| **Clear markers** | Removes the markers from the canvas. |
| **Remaining Copper** | Makes a Gerber of the copper that remains after the milling. |

## Advanced

- The check finds shorts, opens, cuts through copper, removed copper, thin necks and slivers. Each finding has coordinates, identities and a value.
- The check uses the executable G-code, the tool diameters and the cutting depth. It handles V-cutters, full-circle arcs and moves that cross the board surface.
- If the evidence is not complete, the result is marked as approximate. An invalid tool, or a change of units inside a program, is refused.
- Each output button is enabled only when its findings or its remaining copper exist. Both buttons refuse results whose sources changed. **Make object** can be undone.
- If you edit or remove a source, the old results and markers are removed. If you change the selected jobs or the parameters, the earlier result is cancelled.
- The Tcl command `milledcheck` returns a report and can make an unplotted Gerber with `-outname`.

## See also

- [Isolation Routing](Isolation-Routing)
- [Non-Copper Clearing](Non-Copper-Clearing)
- [Paint](Paint)
- [CNCJob Object](CNCJob-Object)