**FlatCAM Evo** is a free, open-source 2D CAM program. It changes the files of a design into the G-code that a CNC router, a CNC mill or a laser needs. This wiki is the user manual of FlatCAM Evo.

> **Screenshot placeholder:** `images/home-1.png` — The main window with a loaded PCB: copper isolation paths, drill holes and the board cutout on the canvas.

## What FlatCAM Evo is

FlatCAM Evo started as a tool to make printed circuit boards (PCB) on a desktop CNC machine. PCB work is still its main job. But the program slowly grows into other areas: general 2D milling, laser engraving and cutting, drawing from DXF, SVG, PDF and images, and direct machine control.

FlatCAM Evo continues [FlatCAM](http://flatcam.org) by Juan Pablo Caram. It has a PyQt6 interface, a fast OpenGL canvas, many plugins and a Tcl scripting shell.

## What you can do with it

| Area | What the program does |
|---|---|
| PCB isolation | Cuts paths around the copper tracks and pads. See [Isolation Routing](Isolation-Routing). |
| Copper removal | Removes the copper that the board does not use. See [Non-Copper Clearing](Non-Copper-Clearing). |
| Drilling and slots | Drills holes and mills slots from Excellon files. See [Drilling](Drilling) and [Milling](Milling). |
| Board cutout | Cuts the board out of the stock, with tabs. See [Cutout](Cutout). |
| 2-sided boards | Mirrors the layers and makes alignment holes. See [Double-Sided](Double-Sided). |
| Production | Panels, solder paste, films, fiducials, copper thieving. See [Panelize](Panelize) and [Solder Paste](Solder-Paste). |
| General 2D CAM | Mills or engraves any 2D shape from DXF, SVG, PDF, HPGL2 or images. See [Importing Files](Importing-Files). |
| Laser | Makes G-code for laser machines with laser preprocessors. See [Preprocessors](Preprocessors). |
| Machine control | Sends G-code to the machine and measures the board height (in development). See [G-code Sender](GCode-Sender). |
| Automation | Runs Tcl scripts and works without a window. An AI client can work in the open window. See [Tcl Scripting](Tcl-Scripting) and [Automation](Automation). |

## How it works in 4 steps

1. **Load** the files of the design: Gerber, Excellon, board files, DXF, SVG, PDF or images.
2. **Prepare** the objects: move, mirror, rotate, scale, panelize or edit them.
3. **Make** the toolpaths with a plugin. A toolpath is a Geometry object.
4. **Create a CNC job**, check it on the canvas, and save the G-code for your machine.

## Where to start

| If you are... | Read this |
|---|---|
| New to FlatCAM Evo | [Installation](Installation), then [Getting Started](Getting-Started) |
| Missing a parameter in a panel | [Beginner and Advanced mode](User-Interface#beginner-and-advanced-mode): the default Beginner mode hides some parameters |
| Ready to make a first board | [Tutorial: Single-Sided PCB](Tutorial-Single-Sided-PCB) |
| Making a 2-sided board | [Tutorial: Double-Sided PCB](Tutorial-Double-Sided-PCB) |
| Looking for a menu or a button | [User Interface](User-Interface) and [Keyboard Shortcuts](Keyboard-Shortcuts) |
| Looking for one parameter | The page of the plugin, or [Preferences](Preferences-Overview) |
| An advanced user | [Tools Database](Tools-Database), [Automatic Tool Changer](Automatic-Tool-Changer), [Preprocessors](Preprocessors), [Tcl Command Reference](Tcl-Command-Reference) |
| A developer or translator | [Developer Guide](Developer-Guide) and [Translating](Translating) |

## Manual contents

- **Start here:** [Installation](Installation) · [Getting Started](Getting-Started) · [Single-Sided PCB](Tutorial-Single-Sided-PCB) · [Double-Sided PCB](Tutorial-Double-Sided-PCB) · [User Interface](User-Interface) · [Keyboard Shortcuts](Keyboard-Shortcuts) · [Glossary](Glossary) · [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
- **Files and projects:** [Projects](Projects) · [Importing Files](Importing-Files) · [Exporting Files](Exporting-Files) · [Command Line and Headless](Command-Line-and-Headless) · [Updates](Updates)
- **Objects:** [Overview](Objects-Overview) · [Gerber](Gerber-Object) · [Excellon](Excellon-Object) · [Geometry](Geometry-Object) · [CNCJob](CNCJob-Object) · [Script](Script-Object) · [Document](Document-Object) · [Object Operations](Object-Operations)
- **Editors:** [Gerber Editor](Gerber-Editor) · [Geometry Editor](Geometry-Editor) · [Excellon Editor](Excellon-Editor) · [G-code Editor](GCode-Editor)
- **PCB operations:** [Isolation Routing](Isolation-Routing) · [Non-Copper Clearing](Non-Copper-Clearing) · [Paint](Paint) · [Cutout](Cutout) · [Drilling](Drilling) · [Milling](Milling) · [Follow](Follow) · [Double-Sided](Double-Sided) · [Solder Paste](Solder-Paste) · [Film](Film) · [Panelize](Panelize) · [Copper Thieving](Copper-Thieving) · [Fiducials](Fiducials) · [Markers](Markers) · [Punch Gerber](Punch-Gerber) · [Invert Gerber](Invert-Gerber) · [Etch Compensation](Etch-Compensation) · [Extract](Extract) · [Milled Check](Milled-Check) · [Rules Check](Rules-Check) · [QR Code](QRCode)
- **Utility plugins:** [Align Objects](Align-Objects) · [Calculators](Calculators) · [Distance](Distance) · [Object Distance](Object-Distance) · [Optimal](Optimal) · [Move](Move) · [Transform](Transform) · [Subtract](Subtract) · [Image Import](Image-Import) · [PDF Import](PDF-Import) · [PCB Wizard](PCB-Wizard) · [Report](Report) · [Tcl Shell](Tcl-Shell) · [Automation](Automation)
- **Machine control (in development):** [G-code Sender](GCode-Sender) · [Levelling](Levelling) · [E-Cut](E-Cut)
- **Advanced:** [Tools Database](Tools-Database) · [Machine Profiles](Machine-Profiles) · [Automatic Tool Changer](Automatic-Tool-Changer) · [Preprocessors](Preprocessors) · [Path Optimization](Path-Optimization) · [Tcl Scripting](Tcl-Scripting) · [Tcl Command Reference](Tcl-Command-Reference) · [Developer Guide](Developer-Guide) · [Translating](Translating)
- **Preferences:** [Overview](Preferences-Overview) · [General](Preferences-General) · [Gerber](Preferences-Gerber) · [Excellon](Preferences-Excellon) · [Geometry](Preferences-Geometry) · [CNCJob](Preferences-CNCJob) · [Plugins](Preferences-Plugins) · [Utilities](Preferences-Utilities)

## Links

- Source code and releases: [github.com/MariusAdrian88/FlatCAM_Evo](https://github.com/MariusAdrian88/FlatCAM_Evo)
- Stable code: branch `main`. Development code: branch `1.0`.
- Video tutorials: [YouTube playlist](https://www.youtube.com/playlist?list=PLVvP2SYRpx-AQgNlfoxw93tXUXon7G94_)
- Bug reports: [GitHub Issues](https://github.com/MariusAdrian88/FlatCAM_Evo/issues)

FlatCAM Evo is free software under the MIT license.
