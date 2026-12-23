Automation lets an AI client work in the open FlatCAM window. The connection uses MCP (Model Context Protocol). You decide what the client can do, and FlatCAM asks you before an important action.

> **Experimental:** This tool is new. Check the result of an AI client before you use it, above all the G-code before you cut. Machine control has not been tested on a real machine yet: stay at the machine and keep the emergency stop in reach.

## Where to find it

- Menu: **Plugins** > **Automation**.
- In an editor: the **Automation** button at the top of the editor panel.
- Preferences: **AI working instructions**. See [Preferences General](Preferences-General#app-preferences).

## Quick start

1. Open the Automation plugin.
2. Select **Connect an AI client…**. Select your client, copy the text and put it in the place that the dialog names. You do this once.
3. Tick the permissions that the client needs in **External permissions**. All are off at first. **Inspection** is necessary for almost all work.
4. Select **Start MCP**.
5. Start the AI client and give it the task.

> **Screenshot placeholder:** `images/Automation-1.png` - the Automation panel with a connected client.

## Connect an AI client

The dialog **Connect an AI client** shows the text for each client and the place for it.

| Client | Where the text goes |
|---|---|
| **Any client** | The MCP server settings of the client. The text has the command, the arguments and a JSON block. |
| **OpenCode (version 2)** | The file `.config/opencode/opencode.json` in your user folder. |
| **Codex** | The end of the file `.codex/config.toml` in your user folder. |
| **Claude Code** | Run the command once in a terminal. For some paths the text is a JSON block for the file `.claude.json` in your user folder. |
| **Windsurf** | The file `mcp_config.json` that **Open MCP config file** in Cascade opens. |
| **Antigravity** | The file `.gemini/config/mcp_config.json` in your user folder. |
| **Direct HTTP** | The MCP settings of a client that connects by HTTP. Some clients name `url` as `serverUrl`. |

- If the file already has other servers, add only the `flatcam` part.
- All texts, except **Direct HTTP**, have no secret. The client starts a small FlatCAM program (`--mcp`) that passes the calls to the open window. You do not copy the text again.
- **Direct HTTP** needs a running server. **Copy with token** copies a text with a secret. Do not share it. It stops working when you select **Stop MCP**. Copy it again after each start. If the clipboard still has the text at the stop, FlatCAM clears the clipboard.

## Start MCP and Stop MCP

- **Start MCP** opens the server. It listens only on this computer. To change the port, select the information button next to the title while the server is stopped.
- FlatCAM keeps the permissions for the next session. At the first **Start MCP** after a restart, it lists them and asks you to confirm.
- The server stops when you select **Stop MCP**, when you close FlatCAM and when the critical error window opens.
- The server stays on when you open a new project or change the project tab.
- Only 1 AI client can be connected. A second client gets the message that FlatCAM is in use. A client that made no call for 1 minute gives up its place to a new client, unless it has an open edit. A Direct HTTP client that is gone loses its place after 10 minutes.
- If FlatCAM cannot write the session file, the panel shows **Only Direct HTTP is available**.

## Profiles

**MCP profile** sets the tools that a **Direct HTTP** client gets. A client that starts the FlatCAM program always gets the **Menu** tools.

| Profile | Tools |
|---|---|
| **Menu (recommended)** | A short list of tools with many actions. This is the default. |
| **Full** | All available tools. |
| **Compact** | 3 tools that search, describe and run all operations. |

The **Menu** tools:

| Tool | Use |
|---|---|
| `flatcam_status` | The project: units, objects, sizes, blocked permissions and your notes. |
| `flatcam_project` | Import, export, new, open, save, checkpoint, origin, units and workflows. |
| `flatcam_objects` | Rename, copy, delete, merge, move, rotate, mirror, scale, align, show or hide objects, undo and redo. |
| `flatcam_shapes` | Pads, tracks, regions, holes, slots, paths, apertures and drill tools inside 1 object. |
| `flatcam_cam` | Isolation, copper clearing, paint, cutout, milling, panel, film, fiducials and more. |
| `flatcam_gcode` | Make, check, read, change and export G-code, levelling and calculators. |
| `flatcam_inspect` | Pictures, measurements, design checks and 3D views. |
| `flatcam_settings` | Tools database, preprocessors, machine profiles, preferences and text documents. |
| `flatcam_machine` | The connected CNC machine. |
| `flatcam_help` | The arguments of an action. |

## Permissions

The check boxes in **External permissions** set what the client can do: **Inspection**, **Capture**, **Creation**, **Modification**, **Shape removal**, **Object deletion**, **File saving**, **File reading**, **Project management**, **Session settings** and **Machine control**. If a permission is off, the client gets the name of the check box that you must tick.

If you clear a check box while a client is connected, FlatCAM disconnects the client and rolls back its open edit. The client can connect again.

## Questions of FlatCAM

**FlatCAM does not ask** to create, change or delete objects, to add exclusion zones, to save the open project or to hold and stop the machine. Use undo if a change of an object is wrong. A save of the client keeps the previous project file as `<name>.FlatPrj.bak`.

**Files.** FlatCAM asks once for a folder: 1 question to read files and 1 question to create files. The answer also applies to the subfolders. It ends at **Stop MCP**, at **Disconnect** or when you clear **File reading** or **File saving**. For a drive root, your home folder, a system folder and a folder that contains one of them, FlatCAM asks for each file.

**FlatCAM asks each time** before the client:

- connects the machine, starts or resumes a job, moves the head or sets the spindle on;
- sets the spindle off while a job runs (the tool can break);
- saves or imports preferences, or takes the project settings as preferences;
- selects a machine profile, changes the script folder or clears the recent files;
- deletes exclusion zones;
- changes G-code text (you see the difference first);
- closes a project and discards unsaved changes;
- converts the units when there is an undo history (the history is then deleted).

A question about files, documents, projects, settings or the G-code export closes after 60 seconds without an answer. The client then gets a "cancelled" result.

## The connected client

- The panel shows the name of the client.
- **Disconnect** removes the client. FlatCAM refuses it until the next **Start MCP**, and its folder permissions end.
- **Stop** ends an open edit of the client and rolls it back. The client stays connected. If there is no edit of the client, **Stop** stops the playback.
- A stop or hold of the machine always works, also while another call runs.

## Undo of AI changes

- You can undo a change of the client with the normal **Undo** of FlatCAM.
- The client can undo and redo only its own changes. If the last change is yours, the client cannot undo it. It asks you to do it.

## While an editor is open

When you edit an object, the client can only read, look and measure. A read shows the last saved state of that object. All changes are refused until you save or close the editor. Only you can save or close your editor. A stop or hold of the machine still works.

A tool that waits for a click on the canvas also blocks changes until you finish or close it.

A client with the **Full** or **Compact** profile can open an edit session itself. Then use the **Session** part of the panel.

## What the AI can and cannot do

The client can use the tools of the lists above: import and export, edit objects and shapes, make toolpaths and G-code, check the design and, with your approval, control the machine. It does not use your mouse or keyboard. It can create and save script objects, but it has no tool that runs them. It creates new files and does not replace existing files, except the open project file.

## Panel

| Control | Description |
|---|---|
| **Mode** and **Interval** | How batches play back: **Live**, **Animated** (step by step) or **Instant**. |
| **Pause**, **Step**, **Stop** | Control the playback. |
| **Highlights**, **Follow the AI view**, **Outline inspected area** | Show on the canvas what the client does. |
| **Grouped undo** | 1 batch is 1 undo step. |
| **Accept**, **Rollback** | Keep or discard the changes of the edit session. **Rollback** asks first if there are changes. |
| **Delete object…**, **Save file…** | Delete the selected object, or save the selected Gerber object to a file. |
| **Record**, **Save recording**, **Replay**, **Step back** | Record an edit session and play it again in an editor. |

## Messages

| Message | Meaning and action |
|---|---|
| **FlatCAM MCP is not running** | FlatCAM is closed or **Start MCP** was not selected. Open FlatCAM, select **Start MCP** and tell the client. |
| **FlatCAM is in use by …** | Another client has the place. Wait 1 minute or select **Disconnect**. |
| **The user disconnected this client** | You selected **Disconnect**. To allow the client again, select **Stop MCP** and then **Start MCP**. |
| **FlatCAM closed the connection during the call** | The action can be done or not done. The client must check the status first. |
| **project_changed** | You opened, made or changed to another project, or FlatCAM was restarted, after the client read it. Changes are refused. The client asks you and continues only if the task is for the new project. |

## See also

- [Preferences General](Preferences-General)
- [Projects](Projects)
- [Tcl Scripting](Tcl-Scripting)
