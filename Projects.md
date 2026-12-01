A project is one `.FlatPrj` file. It holds the objects of the Project tab, their options, and the work in the plot area. FlatCAM Evo can keep several projects open. Each project has its own Undo and Redo history.

## Where to find it

- **File** > **New Project** (Ctrl+N): creates a blank project.
- **File** > **Open** > **Open Project** (Ctrl+O): opens a `.FlatPrj` file.
- **File** > **Save** > **Save Project** (Ctrl+S): saves the active project.
- **File** > **Save** > **Save Project As** (Ctrl+Shift+S): saves the active project to a new file.
- **File** > **Recent projects**: lists the last opened projects. A separator and a clear entry end the list.
- Project selector: the combo box above the Project tab tree. Right-click it for the project commands: **New Project**, **Open Project...**, **Import...**, **Save Project**, **Rename Project...**, **Close Project**, **Close All Projects**.

> **Screenshot placeholder:** `images/Projects-1.png` - the **File** menu open, with the **New Project**, **Open**, **Save** and **Recent projects** entries visible.

> **Screenshot placeholder:** `images/Projects-2.png` - the project selector combo box above the Project tab tree, with its right-click menu open.

## Quick start

1. Select **File** > **New Project**. The Project tab shows an empty project named **New Project - Not saved**.
2. Import your files. Use **File** > **Import** or drag and drop them into the window. See [Importing Files](Importing-Files).
3. Press Ctrl+S. If the project has no file yet, the save dialog opens. Save it as a `.FlatPrj` file.
4. To open the project again, press Ctrl+O. Select the `.FlatPrj` file. The project opens as a new project in the list.

## Parameters

### File dialogs

| Parameter | Description | Default |
|---|---|---|
| File type | **FlatCAM Project .FlatPrj (\*.FlatPrj)** is the filter for **Open Project** and **Save Project As**. **All Files (\*.\*)** is also listed. | — |

### Save settings (Preferences > General)

| Parameter | Description | Default |
|---|---|---|
| **Save Compressed Project** (`global_save_compressed`) | Checked: the project file is saved compressed with Zstandard. Unchecked: the project file is saved uncompressed. | Checked |
| **Compression** (`global_compression_level`) | The Zstandard compression level used when saving a project, from 1 to 22. Higher values give smaller files and slower saves. Used only when **Save Compressed Project** is checked. | 3 |

### Project options (Preferences > General)

| Parameter | Description | Default |
|---|---|---|
| **Project Caching** (`global_project_caching`) | Keeps the prepared plot shapes in memory when switching projects. Switching is faster and the application uses more RAM. Closing a project releases its cached shapes. See Advanced. | Unchecked |
| **Show Project** (`global_project_at_startup`) | Shows the project, selected and tool tab area at startup. | Unchecked |
| **Check for updates automatically** (`global_version_check`) | Checks for a new version at startup. See [Updates](Updates). | Checked |
| **Update source** (`global_update_provider`) | **GitHub**: the GitHub Releases of the project. **Digi (legacy)**: the former Digi public share. | GitHub |

### Undo history (Preferences > General)

| Parameter | Description | Default |
|---|---|---|
| **Undo steps** (`global_history_steps`) | The number of actions that Undo can go back, for each project. Range 1 to 1000. | 100 |
| **Undo RAM** (`global_history_memory_mb`) | The memory that the Undo history can keep for each project, in megabytes. The oldest steps are dropped first. Range 16 to 4096. | 256 MB |

### Recent list

| Parameter | Description | Default |
|---|---|---|
| `global_recent_limit` | The maximum number of items in the **Recent projects** and **Recent files** lists. This setting has no control in Preferences. | 10 |

## Project units

- The **Units** setting in **Preferences** > **General** sets the units of new projects: **Metric (mm)** or **Imperial (in)**. A change of this setting does not convert the open project. The default is `MM` (key `global_default_units`).
- To convert the open project, select **Edit** > **Convert Project Units**, or press **Q**. The command converts to the other unit. A confirmation box asks **Convert the open project to MM?** (or **IN**). All objects are scaled. The undo history of the project is cleared.
- You can also right-click the units label in the status bar. The menu has **Metric** and **Inch**. The entry for the current units is checked. Your choice starts the same conversion with the same confirmation.
- If the conversion fails, the changes to the project data are rolled back. The conversion is refused while an editor is open or while the application is busy. It is also refused for an imported G-code job that has expressions in its program.
- The Tcl command `convert_units -units IN` (or `MM`) does the same without a confirmation. See [Tcl Command Reference](Tcl-Command-Reference). The Tcl command `set_sys units` converts the project in the same way.
- A tool library keeps the units in which it was made. Tools that you add from a library in other units are converted. See [Tools Database](Tools-Database).
- Application defaults that you save stay in millimeters, also when an inch project is open.
- A setting is read in this order: the value of the project, the saved Preferences, and then the factory value. The factory value is used only if the project and the Preferences do not hold the setting.

## Undo and redo of the plot

**Enable Plot** and **Disable Plot** (the **Plot** check box, the context menu and the commands for the selected, the non-selected and all objects) are steps in the Undo and Redo history. Undo restores the visibility that each object had before. Redo applies the change again. An action that changes no visibility adds no step. One action on many objects is one step. An object whose plot you switch on is drawn over the other objects.

## Welcome screen

The Welcome screen shows the recent files, by file type, and the commands to open or create a file. Its categories are **Project**, **PCB Manufacturing files**, **Geometry** and **PCB Boards**.

- The list shows only the recent files that are on the disk. The screen checks the disk again each time it opens, and only for the file type that you selected.
- Right-click a recent file to open the menu. **Open folder** opens the folder of the file in the file manager of the system. **Copy link** copies the folder path to the clipboard. The menu is not shown on empty space.
- A project that you save goes to the top of the recent projects, in the Welcome screen and in the **Recent projects** menu. The **Recent** menus show the full path of a file as a tooltip.

## Advanced

- **File format.** The project is a JSON document. It is written as a stream. When **Save Compressed Project** is checked, the stream is compressed with Zstandard. The loader also reads LZMA files from older versions and uncompressed files.
- **Saving runs in a background task.** A save does not block the window. Switching projects is not allowed while an editor is open or while a task runs.
- **Renaming a project.** **Rename Project...** saves the project as `<new name>.FlatPrj` in the same folder. The old file stays on disk.
- **Project caching.** With **Project Caching** checked, the plot shapes of an inactive project stay in memory and are hidden. A switch back to that project does not plot all the shapes again. Unchecked, the shapes of an inactive project are removed from memory, and the project is plotted again on the next switch.
- **Undo memory.** Both Undo limits apply to each project. When either limit is reached, the oldest steps are removed.
- **Autosave.** FlatCAM Evo has no autosave. The old autosave settings are removed when the preferences load.
- **Backup.** FlatCAM Evo has no project backup. The **Backup** entries in the **File** menu work with the preferences, not with the projects.
- **Tcl.** Scripts can open and save projects. The Tcl command classes are `TclCommandOpenProject` and `TclCommandSaveProject`. See [Tcl Command Reference](Tcl-Command-Reference).
- **Command line.** A `.FlatPrj` file given on the command line opens at startup. See [Command Line and Headless](Command-Line-and-Headless).

## See also

- [Importing Files](Importing-Files): how to add files to a project.
- [Exporting Files](Exporting-Files): how to write files from a project.
- [User Interface](User-Interface): the File menu and the Project tab.
- [Preferences General](Preferences-General): the Save Settings and Project options.
- [Updates](Updates): the update settings and the data folders.
- [Command Line and Headless](Command-Line-and-Headless): opening a project at startup.
- [Tcl Command Reference](Tcl-Command-Reference): the Tcl commands for projects.
