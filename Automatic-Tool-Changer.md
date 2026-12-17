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
5. Or set the number in the job: select the tool row in Milling or Drilling and set **ATC Tool**.
6. Select a preprocessor with M6 in its tool change (for example `default`, `GRBL_11`, `Mach3`). See [Preprocessors](#preprocessors).
7. Turn **Tool change Z** on and generate the CNCJob object. Read the messages in the status bar and in the Tcl Shell.
8. Open the G-code and check the T numbers. See [The G-code](#the-g-code).

## Parameters

| Parameter | Where | Description | Default |
|---|---|---|---|
| **ATC** (checkbox) | Preferences > CNC-JOB > General | The machine has an automatic tool changer. On: the tools use their **ATC Tool** numbers as T numbers, and the pause (M0) after the M6 tool change is removed from the G-code. Off: the G-code is the same as before the option existed. The numbers of the tools are kept, but they are not shown and not used. It is an application setting, not a project setting. | Off (`cncjob_atc`) |
| **ATC Tool** | Milling, Drilling, Tools Database | The T number of the tool in the automatic tool changer. One number for each tool row. Range 0 to 9999. 0 = automatic. Shown only with **ATC** on, in Beginner and in Advanced mode. | 0 (`atc_tool_number`) |

- Click a tool row in Milling or Drilling: the field shows the number of that tool. 0 is normal until you assign a number.
- The key `atc_tool_number` is stored in the data of each tool. It has no `tools_` prefix, and it has no default in Preferences: a tool without the key is automatic.

## Advanced

### Automatic numbers

A tool with **ATC Tool** = 0 gets an automatic number when the job is made:

- The automatic number is the row ID of the tool.
- If another tool of the job has that number assigned, the tool gets the next free number after its row ID.
- Two automatic tools never share a number.
- The result does not depend on the order of the rows.

Example: tool 1 is automatic and tool 2 has **ATC Tool** = 1. Tool 2 is T1. Row ID 1 is taken, so tool 1 gets T2.

With **Tool change Z** on, the job shows these warnings once, with its first tool:

| Message | Meaning |
|---|---|
| `ATC: tools without an ATC number use an automatic number: 2 -> T2` | The list of the automatic tools and their T numbers. Check that these slots hold the correct cutters, or assign numbers. |
| `ATC: tools with different diameters share the ATC number: T6` | Two tools with different diameters have the same number. One of them is the wrong cutter. Correct the numbers. |

Two operations can share one number on purpose: for example a roughing and a finishing pass with the same cutter. With the same diameter, there is no warning.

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

The number belongs to one physical cutter. Another diameter is another cutter, so the number goes to 0 (automatic) when:

- You change the diameter of a tool in the tool table of Milling, Isolation Routing, Non-Copper Clearing or Paint.
- You change the diameter of a tool in the [Geometry Editor](Geometry-Editor) or in the [Excellon Editor](Excellon-Editor).
- Cutout uses another diameter than the database tool.

The number does not change when:

- You change the diameter of a tool in the Tools Database. The tools in a project are copies.
- You click **Apply parameters to all tools**. This button does not copy **ATC Tool**: each tool keeps its own number.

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

With **ATC** off, the G-code is the same as before the option existed, also for tools that hold a number.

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

> **Note:** Turn **ATC** on before a join, before you save an edit in the Excellon Editor, and before a Drilling job with more objects.

### Tcl

- Turn the option on for the session: `set_sys cncjob_atc true`. Turn it off: `set_sys cncjob_atc false`. Use `save_sys` to keep the value. See [Tcl Command Reference](Tcl-Command-Reference#set_sys).
- `cncjob` and `drillcncjob` use the **ATC Tool** numbers that the tools hold. The commands have no option for the number: set it in the Tools Database or in the plugins.
- `drillcncjob`, `join_excellon` and `join_geometry` keep tools with different numbers separate when the option is on.

```tcl
set_sys cncjob_atc true
drillcncjob board.drl -drilled_dias all -toolchange 1 -pp GRBL_11
```

### Troubleshooting

| Problem | Cause and action |
|---|---|
| The **ATC Tool** field is not visible. | **ATC** is set in Preferences but not applied. Click **Apply** or **Save** in Preferences. |
| The **ATC Tool** field shows 0 for each tool. | Normal: 0 = automatic. Assign the numbers in the field, or in the Tools Database before you add the tools. A tool that was added before you set the number in the database keeps 0. |
| The number went back to 0. | The diameter of the tool changed in the plugin or in an editor. Set the number again. |
| The warning `ATC: tools with different diameters share the ATC number`. | Two cutters have the same slot number. Correct the numbers. |
| The warning `ATC: tools without an ATC number use an automatic number`. | Some tools have no number. Check the listed T numbers against the slots, or assign numbers. |
| The pause (M0) is still in the G-code. | The preprocessor has no M6 (a manual change), or the tool change has a probe move. Select a preprocessor with M6. |
| No tool change in the G-code. | **Tool change Z** is off. Turn it on. |
| Isolation Routing, Non-Copper Clearing or Paint refuses a second tool with the same diameter: "Tool already in Tool Table". | These plugins accept one tool for each diameter. Milling refuses a tool with the same diameter when all its other settings are also the same. Use another object (or another operation) for the second cutter. |
| Two tools merged into one, with one number. | **ATC** was off during the join, the editor save or the job. Turn **ATC** on and do the operation again. |

## See also

- [Preferences CNCJob](Preferences-CNCJob) - the **ATC** option.
- [Milling](Milling) and [Drilling](Drilling) - the **ATC Tool** field.
- [Tools Database](Tools-Database) - set the numbers one time.
- [Preprocessors](Preprocessors) - the tool change of each machine.
- [CNCJob Object](CNCJob-Object) - the G-code.
- [Tcl Command Reference](Tcl-Command-Reference) - `set_sys`, `cncjob`, `drillcncjob`, `join_excellon`, `join_geometry`.
