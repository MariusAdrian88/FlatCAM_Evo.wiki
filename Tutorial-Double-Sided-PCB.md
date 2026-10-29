This tutorial makes the machine code for both sides of a double-sided board. You make the top side first. Then you use the **2-Sided** plugin to mirror the bottom layers, and add alignment holes. You turn the board over between the two sides.

Read [Tutorial Single-Sided PCB](Tutorial-Single-Sided-PCB) first. The steps for one side are the same.

## The idea

A double-sided board has copper on both sides. When you mill the bottom side, the board is turned over. The bottom layer must be mirrored so that it lines up with the top layer after the turn. The alignment holes are the reference points for the second side.

The steps are:

1. Prepare the top side. Make the isolation, the drill paths and the CNC jobs.
2. Mirror the bottom side with the **2-Sided** plugin. Create the alignment holes.
3. Prepare the bottom side. Make the isolation and the CNC jobs from the mirrored objects.
4. Mill the top side. Turn the board over. Mill the bottom side. Use the alignment holes.

> **Screenshot placeholder:** `images/Tutorial-Double-Sided-PCB-1.png` — a diagram of the board turned over around the axis, with the alignment holes marked.

## What you need

- Gerber copper files of the top and bottom layers.
- The Gerber outline (board edge).
- The Excellon drill file (the drills of both sides).
- The tool diameters of your tools. Include a tool for the alignment holes.
- A plan for how you turn the board: the axis of the turn, and how you fix the board.

## Step 1: Load the files

1. Open the top copper with **File > Open > Open Gerber** (`Ctrl+G`).
2. Open the bottom copper with the same command.
3. Open the outline with the same command.
4. Open the drill file with **File > Open > Open Excellon** (`Ctrl+E`).

> **Screenshot placeholder:** `images/Tutorial-Double-Sided-PCB-2.png` — the **Project** tab with the top, bottom, outline and Excellon objects.

## Step 2: Prepare the top side

1. Make the isolation of the top copper. Use **Plugins > Isolation** and click **Generate Geometry**. See [Isolation Routing](Isolation-Routing).
2. Make the CNC job of the isolation with **Plugins > Milling**. Click **Generate CNCJob object**. See [Milling](Milling).
3. Drill the holes of the top side with **Plugins > Drilling** (`Alt+D`). Only drill the holes that you want to drill from the top. See [Drilling](Drilling).

Do not save the top side G-code yet. You save all the G-code after the second side is ready.

## Step 3: Mirror the bottom side with 2-Sided

The **2-Sided** plugin mirrors an object for the bottom side. It shows the bounds and the center of the selection.

1. Click **Plugins > 2-Sided** (`Alt+U`). The **2-Sided** panel opens in a new tab of the side panel.
2. In **Target**, select the type of the object to mirror, for example **Gerber**.
3. Select the bottom copper object as the source.
4. In **Mirror Operation**, set **Axis** to **X** or **Y**. X mirrors the object vertically. Y mirrors it horizontally.
5. In **Reference**, choose the reference of the mirror: **Point**, **Box** or **Snap**.
   - **Point**: type the coordinates (x, y) of the point that the axis goes through, and click **Add**.
   - **Box**: select a box object. Click **Calculate Bounds Values**. The center of its bounds is the reference.
   - **Snap**: click **Pick hole**, then click a drill hole of the selected Excellon object on the canvas.
6. Click **Mirror**. The mirrored object is created.

In the Beginner view, the **Source Objects** section has the lists **Top**, **Bottom** and **Drills**. Set **Type** to **L-R** or **T-B**, the way you turn the board.

> **Screenshot placeholder:** `images/Tutorial-Double-Sided-PCB-3.png` — the **2-Sided** panel with the **Source Object**, the axis and the **Reference** choices.

> **Note:** The axis and the reference must match the way you turn the board. Check the result with the outline.

### Check the mirror

1. Show the top copper and the mirrored bottom copper on the canvas.
2. Check that the mirrored bottom copper lines up with the top copper when the board is turned over.
3. If the holes do not line up, check the reference point and the axis. Undo with `Ctrl+Z` and try again.

> **Screenshot placeholder:** `images/Tutorial-Double-Sided-PCB-4.png` — the top copper and the mirrored bottom copper plotted together, with the holes at the same positions.

## Step 4: Create the alignment holes

Alignment holes are drilled in the board before you mill. They are the reference for the second side.

1. In the **Alignment Drills** section, turn on **Enable**.
2. Set **Drill Dia** to the diameter of the alignment drill.
3. Set **Offset**, the distance of the alignment holes from the objects.
4. Click **Generate**. This makes the alignment holes.
5. To add the holes to an existing Excellon object, turn on **Add to selected Excellon** and select the Excellon object first.
6. In the Advanced view, use the **PCB Alignment** section. Type the hole coordinates in **Drill Coordinates**, for example `(x1, y1), (x2, y2)`. Then click **Create Excellon Object**.

> **Screenshot placeholder:** `images/Tutorial-Double-Sided-PCB-5.png` — the **Alignment Drills** section and the **PCB Alignment** section with the **Create Excellon Object** button.

Use at least 2 alignment holes. Place them outside the copper, near the corners of the board.

### Automatic alignment

If you turn on **AutoAlign**, FlatCAM Evo registers the bottom layer and the drills to the top layer by translation and rotation. The top layer stays fixed. Use this option only when the layers are close to the right position. Check the result on the canvas.

> **Note:** For a board with wrong positions, use [Align Objects](Align-Objects). It moves an object to the points of another object.

## Step 5: Prepare the bottom side

1. Make the isolation of the mirrored bottom copper. Select the mirrored object and use **Plugins > Isolation**.
2. Make the CNC job of the bottom isolation with **Plugins > Milling**.
3. Drill the holes of the bottom side. Use the Excellon object for the holes that you want to drill from the bottom. Use **Plugins > Drilling**.
4. Make the cutout with **Plugins > Cutout** if the board has one. See [Cutout](Cutout).
5. Make the CNC jobs. Give each job a clear name, for example `board-top-isolation` and `board-bottom-isolation`.

> **Screenshot placeholder:** `images/Tutorial-Double-Sided-PCB-6.png` — the CNCJob objects of both sides in the **Project** tab.

## Step 6: Mill the top side

1. Fix the board in the machine. Use the alignment holes for the pins of the machine.
2. Mill the top isolation and the top drills.
3. Do not mill the bottom side yet.

## Step 7: Turn the board and mill the bottom side

1. Turn the board around the axis that you chose in the **2-Sided** step. Keep the board on the same pins.
2. Check that the alignment holes match the pins.
3. Mill the bottom isolation and the bottom drills.
4. Mill the cutout last.

> **Screenshot placeholder:** `images/Tutorial-Double-Sided-PCB-7.png` — the board on the machine, turned over, with the alignment pins through the alignment holes.

## Step 8: Save the G-code

1. Select each CNCJob object.
2. In the **Properties** tab, click **Save**.
3. Save each job with a clear name. Keep the top and bottom jobs in separate folders if you want.
4. Save the project with **File > Save > Save Project** (`Ctrl+S`).

## Check before you cut

- Check the axis of the mirror against the way you turn the board.
- Check the alignment holes on the canvas. They must be inside the board.
- Check that the bottom copper is mirrored. The text on the bottom copper must read backwards on the canvas.
- Use a test board first. Check the alignment after the first side.

## See also

- [Tutorial Single-Sided PCB](Tutorial-Single-Sided-PCB)
- [Double-Sided](Double-Sided)
- [Align Objects](Align-Objects)
- [Isolation Routing](Isolation-Routing)
- [Drilling](Drilling)
- [Milling](Milling)
- [Cutout](Cutout)
- [Glossary](Glossary)
