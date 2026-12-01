A machine profile holds the facts of one machine. FlatCAM Evo checks every G-code file against the active profile before it writes the file. Use a profile to find moves that leave the bed, cross an area you must not cut, or exceed the limits of the machine.

## Where to find it

- Menu: **Options** > **Machine Profiles**. The tab opens beside the Tools Database.
- Status bar: the profile selector and a dot. The dot shows the result of the last check.
- Tcl: `list_machine_profiles`, `set_machine_profile` and `check_gcode`. See [Tcl Command Reference](Tcl-Command-Reference#list_machine_profiles).

## Quick start

1. Select **Options** > **Machine Profiles**.
2. Make a profile and set the bed size, the corner of machine zero and the limits.
3. Select the profile in the status bar.
4. Generate a job and save the G-code. The check runs on the text that the app writes.

## Parameters

A profile has these pages: **General**, **Bed**, **Fixed stations**, **Limits**, **Check**, **Exclusions** and **Calibration**. A page for the E-Cut has **Axis motion limits** and **Soft limits**.

| Item | Description |
|---|---|
| Bed | The bed size and the corner of machine zero. The Z travel. The work offset. |
| Fixed stations | The tool change and end stations, and the probe plate. They are machine positions. |
| Defaults | The default preprocessors. |
| Limits | **Max XY feed**, **Max Z feed**, **Max rapid feed**, the spindle RPM range, the laser power range and the cut depth. A limit can be **unset**. |
| Check | For each rule, **Warn** or **Reject**. |
| Exclusions | Permanent exclusion areas in the machine frame. Each area has a strategy. |
| Calibration | A wizard for the XY skew and scale. |

Strategies of an exclusion area:

- **around**: the travel goes around the area.
- **over**: the travel lifts to the over Z before it enters the area.
- **forbid**: the travel goes around, and a cut, a drill point or a station inside the area is an error.

The permanent areas apply to every job, also when the job has its own exclusion areas off.

## Advanced

- **Profile "None".** This is the default. With **None**, every output is the same as the output before this feature.
- **Files.** Each profile is one JSON file in the profiles folder. The project saves the name and the hash of the active profile.
- **Jobs.** An active profile sets the machine facts of new jobs (tool change and end stations, preprocessor) in Milling, Drilling, Solder Paste, Photo Carve and the Tcl drill job. These fields are locked in Preferences and in the plugins. The stations are machine positions. The job gets them in the work frame (station minus the work offset).
- **Check.** The check reads the final G-code text before every file save: the CNCJob save, the batch save, Tcl `write_gcode`, the Solder Paste save, Levelling **Save Probing GCode** and the G-code save of the text editor. It follows G54 to G59, G92, G43/G49 and G53.
- **What it finds.** Moves outside the bed, moves through an exclusion area (the whole swept path), Z above the travel, and feed, RPM and cut depth above the limits. A move that the check cannot resolve is "unverified". The result is "checked", "partially checked" or "violations". The result lists its assumptions.
- **Reject and Warn.** On **Reject**, the app writes no file, does not rename the object, and Tcl `write_gcode` returns an error. On **Warn**, the app asks. The violations dialog shows each violation and can show it on the canvas. The CNCJob plot marks the rejected moves in red.
- **Check results window.** **Show on canvas** draws the markers. **Clear markers** removes them. The window can be minimized. Closing it, or opening new results, clears its markers.
- **Stale jobs.** A job records the profile name and its hash. A job made under another version of the profile shows a "stale" warning on export, with an offer to make it again.
- **Calibration.** The wizard makes an uncorrected test square. You measure the 2 sides and the 2 diagonals. The wizard calculates the correction. It refuses inputs that do not make a parallelogram, a skew above 2 degrees, and a scale outside 0.98 to 1.02. With the calibration on, the output gets the XY correction: arcs become G01 chords within 0.005 mm. A program with a command that the correction does not support (for example G91, G53, G92, G10, G28, G30, G18, G19, R arcs, a unit change, G93 or canned cycles) is refused, with the line of the first such command.
- **Imported and edited G-code.** The app asks whether the text is uncorrected before it corrects it. Tcl `write_gcode` takes `-uncorrected_source yes|no`. Without the flag, the text is not corrected.
- **E-Cut axes.** A profile can hold the velocity cap, the acceleration cap and the soft limits of each E-Cut axis. **Apply machine profile values** in the E-Cut motion settings shows the old and the new values and fills them in only after you confirm.
- **Sender.** The G-code Sender checks the stream against the profile. See [G-code Sender](GCode-Sender). The Sender is in development.

## See also

- [CNCJob Object](CNCJob-Object)
- [Preprocessors](Preprocessors)
- [E-Cut](E-Cut)
- [Tcl Command Reference](Tcl-Command-Reference)