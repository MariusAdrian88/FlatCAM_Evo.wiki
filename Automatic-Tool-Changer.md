A machine with an automatic tool changer (ATC) takes the cutters from fixed slots. The G-code must ask for the number of the slot that holds the correct cutter. Without the ATC option, the T number in the G-code is the row number of the tool in the job (T1, T2 ... Tn), and the machine pauses at each tool change so that the operator can change the cutter by hand. With the ATC option on, each tool uses its own **ATC Tool** number as the T number, and the job does not pause at the tool change. This page explains the option for a beginner and for an advanced user (GitHub issue #106).

## Where to find it

- The switch: **Edit** > **Preferences** > **CNC-JOB** > **General** > **ATC**. See [Preferences CNCJob](Preferences-CNCJob).
- The numbers: the **ATC Tool** field in [Milling](Milling) (the last row of **Parameters for Tool**, below **Dwell**), in [Drilling](Drilling) (the last row of **Parameters for Tool**) and in the [Tools Database](Tools-Database) (below the tolerance fields).
- [Isolation Routing](Isolation-Routing), [Non-Copper Clearing](Non-Copper-Clearing), [Paint](Paint) and [Cutout](Cutout) have no **ATC Tool** field. They keep the number of a tool from the Tools Database.

> **Screenshot placeholder:** `images/Automatic-Tool-Changer-1.png` - The **CNC-JOB** tab of the Preferences with the **ATC** checkbox on, next to the Milling panel that shows the **ATC Tool** field below **Dwell**.

## Quick start

> **WARNING:** With **ATC** on, the job does not stop at a tool change. The machine continues immediately after M6 with the cutter that is in the slot. Do not enable **ATC** for a machine without an automatic tool changer. A number that does not agree with the slot gives a wrong cutter. Run the first job without a board (an "air" run), and check each tool change.

1. Select **Edit** > **Preferences** > **CNC-JOB**. In the **General** group, set **ATC** on.
2. Click **Apply** or **Save**. Only then the **ATC Tool** field appears. It appears at once in the open Milling and Drilling panels and in the open Tools Database.
3. Open the [Tools Database](Tools-Database) (`Ctrl+D`). For each cutter, set **ATC Tool** to the number of its slot in the tool changer. Click **Save**.
4. Add the tools to the job from the database (**Pick from DB**, **Search and Add**, or **Load from DB** in Drilling). Each tool brings its number.
5. Or set the number in the job: select the tool row in Milling or Drilling and set **ATC Tool**. Give each cutter its own number.
6. Select a preprocessor with M6 in its tool change (for example `default`, `GRBL_11`, `Mach3`). See [Preprocessors](#preprocessors).
7. Turn **Tool change Z** on and generate the CNCJob object. Read the messages in the status bar and in the Tcl Shell. If 2 different cutters share a number, the job stops with an error and no G-code is made. See [Shared numbers](#shared-numbers).
8. Open the G-code and check the T numbers. See [The G-code](#the-g-code).

## Parameters

| Parameter | Where | Description | Default |
|---|---|---|---|
| **ATC** (checkbox) | Preferences > CNC-JOB > General | The machine has an automatic tool changer. On: the tools use their **ATC Tool** numbers as T numbers, and the pause (M0) after the M6 tool change is removed from the G-code. Off: the T numbers are the row IDs of the tools, and the tool changes keep their pauses. The numbers of the tools are kept, but they are not shown and not used. It is an application setting, not a project setting. | Off (`cncjob_atc`) |
| **ATC Tool** | Milling, Drilling, Tools Database | The T number of the tool in the automatic tool changer. One number for each cutter. Range 0 to 9999. 0 = automatic. Shown only with **ATC** on, in Beginner and in Advanced mode. In Milling with an Excellon target, the field holds the number of the end mill, not the number of the drill. | 0 (`atc_tool_number`; Milling with an Excellon target: `atc_mill_tool_number`) |

- Click a tool row in Milling or Drilling: the field shows the number of that tool. 0 is normal until you assign a number.
- With more than one tool selected in the Tools Table of Milling or Drilling, a number is stored only when all the selected tools are the same cutter. Otherwise nothing is stored, the field shows the number of the shown tool again, and this warning shows: `ATC: an ATC number is one cutter. Select one tool, or tools of the same cutter.` The number 0 is always stored for all the selected tools.
- The key `atc_tool_number` is stored in the data of each tool. It has no `tools_` prefix, and it has no default in Preferences: a tool without the key is automatic.

### The same cutter

The number belongs to one physical cutter. The application decides which tools are the same cutter:

| Tool | Same cutter when |
|---|---|
| A drill (Drilling) | The diameter is the same. The shape does not matter. |
| A flat end mill (shape **C1**, **C2**, **C3** or **C4**) | The diameter is the same. The number of flutes does not matter: a C1 and a C2 tool of one diameter are the same cutter. |
| A ball end mill (shape **B**) | The diameter is the same. |
| A laser tool (shape **L**) | The diameter is the same. |
| A V tool (shape **V**) | The **V-Tip Dia** and the **V-Tip Angle** are the same. The depth (**Cut Z**) does not matter: the same V tool at 2 depths is the same cutter. |

Tools of 2 different shape groups (flat, ball, V, laser) are never the same cutter, also with the same diameter. A tool without a shape is a flat end mill.

### Milling of an Excellon object

In [Milling](Milling) with the Excellon target, the holes are cut with an end mill, not with the drill. The end mill has its own **ATC Tool** number:

- The field shows and stores the number of the end mill of the selected Excellon tool. The number of the drill (from [Drilling](Drilling) or from the Tools Database) is not shown there, and the Milling job never uses it.
- A number from the Tools Database or from Drilling does not go to the end mill. Set the number of the end mill in Milling.
- A new **Milling Diameter**, tool shape, **V-Tip Dia** or **V-Tip Angle** sets the number of the end mill to 0.

## Advanced

### Automatic numbers

A tool with **ATC Tool** = 0 gets an automatic number when the job is made:

- The automatic number is the row ID of the tool.
- If another tool of the job has that number assigned, the tool gets the next free number after its row ID.
- Two automatic tools never share a number.
- An automatic number is never higher than 9999. After 9999, the tool gets the lowest free number from 1.
- The result does not depend on the order of the rows.

Example: tool 1 is automatic and tool 2 has **ATC Tool** = 1. Tool 2 is T1. Row ID 1 is taken, so tool 1 gets T2.

With **Tool change Z** on, the job shows this warning once, with its first tool: `ATC: tools without an ATC number use an automatic number: 2 -> T2`. It lists the automatic tools and their T numbers. Check that these slots hold the correct cutters, or assign numbers.

### Shared numbers

Different cutters of one job with tool changes cannot share an ATC number. The application checks the numbers after it gives the automatic numbers. If 2 different cutters have the same number, the job stops with an error, and no G-code is made:

`ATC: different cutters share an ATC number. No G-code is made. Give each cutter its own number: T5: 0.1, 0.2`

The message lists each shared number with its cutters: the diameter of a flat end mill or a drill (`0.8`), `B 1.0` for a ball end mill, `L 0.1` for a laser tool, or `V 0.2 / 60` for a V tool (V-Tip Dia / V-Tip Angle). Give each cutter its own number, and generate the job again.

- The check applies to [Drilling](Drilling), [Milling](Milling) (Geometry and Excellon targets), Photo Carve and the Tcl commands `cncjob` and `drillcncjob`.
- A job without tool changes (**Tool change Z** off) is not checked.
- The same cutter can share one number on purpose: for example a roughing and a finishing pass with one end mill, or the same V tool at 2 depths. See [The same cutter](#the-same-cutter).
- An automatic number is never shared: it skips the assigned numbers. A shared number always comes from the numbers that you assign, in the plugins or in the Tools Database.

### Tools Database

Set the number one time in the [Tools Database](Tools-Database), and save the database. The number then goes with the tool:

| Plugin | How the tool comes from the database | Where the number is |
|---|---|---|
| [Milling](Milling) | **Pick from DB**, **Search and Add** | The **ATC Tool** field. |
| [Drilling](Drilling) | **Load from DB**, **Search DB** | The **ATC Tool** field. |
| [Isolation Routing](Isolation-Routing), [Non-Copper Clearing](Non-Copper-Clearing), [Paint](Paint) | **Pick from DB**, **Search and Add** | No field. The number goes to the Geometry object that the plugin makes. It shows in Milling when you open that Geometry object. |
| [Cutout](Cutout) | **Pick from DB**, **Search and Add** | No field. The number goes to the Geometry object. If the cut uses another diameter than the database tool, the number is 0. |

- The number is a copy. A later change in the database does not change the tools that are already in a project.
- **Copy from DB** in the database makes another cutter: the copy has the number 0.
- A database tool without a number is automatic (0).
- A record with an invalid number (not a whole number from 0 to 9999) is loaded with 0. A warning names the tool.

### When the number goes to 0

The number belongs to one physical cutter. Another cutter gets the number 0 (automatic). The number goes to 0 when:

- You change the diameter of a tool in the tool table of Milling, Isolation Routing, Non-Copper Clearing or Paint.
- You change the tool shape, the **V-Tip Dia** or the **V-Tip Angle** of a tool in Milling or in Isolation Routing, and the tool becomes another cutter (see [The same cutter](#the-same-cutter)). A change from C1 to C2 keeps the number.
- You change the tool shape in the tool table of Non-Copper Clearing or Paint, and the tool becomes another cutter.
- You change the **Milling Diameter**, the tool shape, the **V-Tip Dia** or the **V-Tip Angle** in Milling with an Excellon target (the number of the end mill).
- You change the diameter of a tool in the [Geometry Editor](Geometry-Editor) or in the [Excellon Editor](Excellon-Editor).
- Cutout uses another diameter than the database tool.
- The Tcl command `cncjob` makes another cutter with `-dia` (a single-tool Geometry) or `-mill_dia` (an Excellon object).
- **Apply parameters to all tools** copies a shape or V-Tip values that make another cutter of a tool (Milling, Isolation Routing, Non-Copper Clearing), or another end mill (Drilling, the number of the end mill).

The number does not change when:

- You change the **Cut Z** of a tool. A V tool at another depth is the same cutter.
- You change the diameter, the shape or the V-Tip values of a tool in the Tools Database. The tools in a project are copies, and the database does not reset the number. With **ATC** on, an edit that makes another cutter of a tool with a number shows a warning: `The cutter changed. Check its ATC Tool number.: T12`. Check that the slot holds the new cutter, or set another number.
- You click **Apply parameters to all tools** and the cutter of the tool stays the same. This button does not copy **ATC Tool**: each tool keeps its own number.

Other rules:

- The spot drill of [Drilling](Drilling) (**Spot drilling**) is another cutter. It does not take the number of the drill. It gets an automatic number.
- A new tool that you add in Milling with a diameter (not from the database) starts with 0.

### The G-code

With **ATC** on, the application changes 3 things:

1. The T number of each tool change is the **ATC Tool** number (or the automatic number).
2. The tool list in the header of the G-code uses the same numbers.
3. In a tool change block with M6 (or M06), the tool change comment gets the keyword `ATC`, and the M0 (or M00) pause directly after the change is removed. `MSG` stays first in the comment, because the controllers look for it.

Example: the `GRBL_11` preprocessor, an Excellon job with 2 tools and **Tool change Z** on. Tool 1 (0.8) has **ATC Tool** = 6. Tool 2 (1.0) is automatic. This G-code was made by the application.

Header, **ATC** off:

```gcode
(Tool: 1 -> Dia: 0.8)
(Tool: 2 -> Dia: 1.0)
```

Header, **ATC** on:

```gcode
(Tool: 6 -> Dia: 0.8)
(Tool: 2 -> Dia: 1.0)
```

Tool change of tool 1, **ATC** off:

```gcode
M5
G00 Z15.0000
G00 X0.0000 Y0.0000
T1
M6
(MSG, Change to Tool Dia = 0.8000 ||| Total drills for tool T1 = 3)
M0
G00 Z15.0000
```

Tool change of tool 1, **ATC** on:

```gcode
M5
G00 Z15.0000
G00 X0.0000 Y0.0000
T6
M6
(MSG, ATC Change to Tool Dia = 0.8000 ||| Total drills for tool T6 = 3)
G00 Z15.0000
```

Tool 2 has no number, so it keeps T2 (its row ID). Its block gets the same changes: `(MSG, ATC Change to Tool Dia = 1.0000 ||| Total drills for tool T2 = 4)` and no `M0`. The job also shows the message `ATC: tools without an ATC number use an automatic number: 2 -> T2`.

With **ATC** off, the T numbers are the row IDs and the pauses stay, also for tools that hold a number.

### Preprocessors

The application changes the text of the tool change block. The preprocessor files are not changed. A preprocessor that you write yourself works with ATC without an edit.

| Tool change block | What ATC does | Preprocessors |
|---|---|---|
| `M6` (or `M06`) and then an `M0` (or `M00`) pause | New T number, the keyword `ATC`, the pause after M6 is removed. A pause line with a comment (`M00 (text)`) keeps its comment. | `default`, `Berta_CNC`, `FluidNC`, `GRBL_11`, `ISEL_CNC`, `Line_xyz`, `Mach3`, `Mach4`, `PlanetCNC`, `UCCNC` |
| `M6` with no pause after it | New T number and the keyword `ATC`. | `grblHAL`, `LinuxCNC` |
| `GETTOOL n` (ISEL ICP language) | New number after `GETTOOL`, and the keyword: `; ATC Changed to Tool Dia = 0.8000`. | `ISEL_ICP_CNC` |
| `M6` and a probe move (`G31`, or `G38.2` to `G38.5`) | New T number and the keyword. All pauses stay. | `Toolchange_Probe_MACH3` |
| No M6: a manual change | Only the tool number in the text changes. The pause stays. No keyword: the operator changes the cutter. | `Default_no_M6`, `GRBL_11_no_M6`, `grblHAL_no_M6`, `Toolchange_Manual`, `Check_points`, `Marlin`, `Repetier`, `NCCAD9`, `Buildbotics`, `Fanuc`, `Haas`, `Heidenhain_ISO`, `Sinumerik`, `TinyG` |
| No tool change block | The tool change does not change. The header tool list uses the new numbers. `hpgl` selects the pen with the number (`SP6;`). | The laser preprocessors, `Roland_MDX_20`, `Roland_MDX_540`, `hpgl` |

- **Toolchange_Probe_MACH3:** the pause after M6 is "CONNECT THE PROBE". Without that pause, the probe move starts with no probe connected. So a tool change block with a probe move keeps all its pauses.
- **Solder paste:** the [Solder Paste](Solder-Paste) tool and the `Paste_` preprocessors are not affected.
- The keyword goes into the first comment of the tool change. A preprocessor that already writes `ATC` there does not get it 2 times.

See also [Preprocessors](Preprocessors#automatic-tool-changer-atc).

### Merge and join

Some operations merge the tools that have the same diameter and the same settings into one tool:

- [Drilling](Drilling): the tools of the job (also the tools of more Excellon objects in one job).
- **Edit** > **Join Objects** and the **Join** entry of the project context menu (see [Object Operations](Object-Operations#join-objects)).
- The save of the [Excellon Editor](Excellon-Editor).
- The Tcl commands `drillcncjob`, `join_excellon` (alias `join_excellons`) and `join_geometry` (alias `join_geometries`).

With **ATC** on, tools with different **ATC Tool** numbers stay separate. With **ATC** off, the numbers are not compared: equal tools can merge, and the merged tool keeps the number of the first tool. The number of the other tool is lost.

A join into an Excellon object (**Join > As Excellon**, also from Geometry objects) keeps tools with different **ATC Tool** numbers separate when **ATC** is on. The number of a Geometry tool becomes the number of the drill in the joined Excellon object. Check the numbers of the joined object in [Drilling](Drilling) before you make the job.

> **Note:** Turn **ATC** on (Preferences > CNC-JOB > **ATC**, then **Apply** or **Save**) before a join, before you save an edit in the Excellon Editor, and before a Drilling job with more objects.

### Tcl

- Turn the option on for the session: `set_sys cncjob_atc true`. Turn it off: `set_sys cncjob_atc false`. Use `save_sys` to keep the value. See [Tcl Command Reference](Tcl-Command-Reference#set_sys).
- `cncjob` and `drillcncjob` use the **ATC Tool** numbers that the tools hold. For an Excellon object, `cncjob` uses the number of the end mill that you set in Milling, never the number of the drill. The commands have no option for the number: set it in the Tools Database or in the plugins.
- `cncjob` with `-dia` (a single-tool Geometry) or `-mill_dia` (an Excellon object) that makes another cutter sets the number of that cutter to 0 for the job.
- With tool changes, `cncjob` and `drillcncjob` fail when different cutters share a number. See [Shared numbers](#shared-numbers).
- `drillcncjob`, `join_excellon` and `join_geometry` keep tools with different numbers separate when the option is on.

```tcl
set_sys cncjob_atc true
drillcncjob board.drl -drilled_dias all -toolchange 1 -pp GRBL_11
```

### Troubleshooting

| Problem | Cause and action |
|---|---|
| The **ATC Tool** field is not visible. | **ATC** is off, or it is set in Preferences but not applied. Set **ATC** on in Preferences > CNC-JOB and click **Apply** or **Save**. |
| The **ATC Tool** field shows 0 for each tool. | Normal: 0 = automatic. Assign the numbers in the field, or in the Tools Database before you add the tools. A tool that was added before you set the number in the database keeps 0. |
| The number went back to 0. | The cutter changed: the diameter in the plugin or in an editor, the tool shape, the **V-Tip Dia**, the **V-Tip Angle**, or the **Milling Diameter** of an Excellon target. Set the number again. |
| The error `ATC: different cutters share an ATC number. No G-code is made. Give each cutter its own number: ...` | Two different cutters of the job have the same number. No CNCJob object is made. Give each cutter its own number, and generate the job again. See [Shared numbers](#shared-numbers). |
| The warning `ATC: an ATC number is one cutter. Select one tool, or tools of the same cutter.` | You typed a number with more than one tool selected, and the tools are different cutters. Nothing was stored. Select one tool, or only tools of the same cutter, and type the number again. |
| The warning `The cutter changed. Check its ATC Tool number.: T12` in the Tools Database. | You changed the diameter, the shape or the V-Tip values of a tool with a number, and it is now another cutter. The tool keeps its number. Check that slot 12 holds the new cutter, or set another number, and save the database. |
| In Milling with an Excellon target, the field shows 0, but the drill has a number in Drilling. | Normal: the end mill has its own number. Set it in Milling. See [Milling of an Excellon object](#milling-of-an-excellon-object). |
| The warning `ATC: tools without an ATC number use an automatic number`. | Some tools have no number. Check the listed T numbers against the slots, or assign numbers. |
| The pause (M0) is still in the G-code. | The preprocessor has no M6 (a manual change), or the tool change has a probe move. Select a preprocessor with M6. |
| No tool change in the G-code. | **Tool change Z** is off. Turn it on. |
| Isolation Routing, Non-Copper Clearing or Paint refuses a second tool with the same diameter: "Tool already in Tool Table". | These plugins accept one tool for each diameter. Milling refuses a tool with the same diameter when all its other settings are also the same. Use another object (or another operation) for the second cutter. |
| Two tools merged into one, with one number. | **ATC** was off during the join, the editor save or the job. Set **ATC** on in Preferences > CNC-JOB, click **Apply** or **Save**, and do the operation again. |

## See also

- [Preferences CNCJob](Preferences-CNCJob) - the **ATC** option.
- [Milling](Milling) and [Drilling](Drilling) - the **ATC Tool** field.
- [Tools Database](Tools-Database) - set the numbers one time.
- [Preprocessors](Preprocessors) - the tool change of each machine.
- [CNCJob Object](CNCJob-Object) - the G-code.
- [Tcl Command Reference](Tcl-Command-Reference) - `set_sys`, `cncjob`, `drillcncjob`, `join_excellon`, `join_geometry`.
