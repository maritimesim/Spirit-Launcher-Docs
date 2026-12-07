# SpiritLauncher User Manual

SpiritLauncher is the desktop UI for installing Spirit versions, managing version-specific content, and configuring the local runtime on a Windows workstation.

The main window is organized around three areas:

- The top toolbar for the operation queue, refresh, application settings, and help.
- The left action buttons for RabbitMQ, Spirit installation, and content downloads.
- The version list, where each installed Spirit version is shown as its own card with launch and maintenance actions.

## Onboarding

The onboarding wizard opens automatically when Spirit Launcher still needs first-time setup. That happens when onboarding has not been completed yet, when no content root folder is configured, or when the K-Sim Connect CLI is not available.

### Step 1: K-Sim Connect CLI

Use the first page to make sure the `kc` CLI is ready:

1. Click **Re-check** to run the detection again.
2. If the CLI is missing, use the **K-Sim CLI installer** link.
3. If the CLI is installed, review the detected version and click **Update** when needed.
4. If you are not logged in, click **Login** and complete authentication in your browser.

You can only move to the next step when the CLI is installed and you are logged in.

### Step 2: Content Root Folder

This step defines the folder Spirit Launcher will use for shared content storage.

1. Click **Browse** and choose the root folder that should hold `Objects`, `Extensions`, `Areas`, and `ContentServer\models`.
2. Review the path in the text box.
3. Click **Next**.

Spirit Launcher creates the `Objects`, `Extensions`, `Areas`, and `ContentServer\models` folders automatically if they do not already exist.

### Step 3: System Folder Check

This step checks whether existing real folders in the system content locations could block symlink-based content activation.

1. Wait for the scan to complete.
2. If no conflicts are found, continue with **Next**.
3. If non-symlink folders are detected, review the warning list.
4. Click **Migrate Folders** to move the detected folders into the content root with safe names.
5. Use **Skip (Not Recommended)** only when you deliberately want to keep the existing system folders unchanged.

The wizard only enables **Next** after the scan is clear or after migration has completed.

### Step 4: Docker Runtime

RabbitMQ depends on a supported Docker runtime.

1. Review the detected runtime status for **Rancher Desktop** and **Docker Desktop**.
2. Select the runtime you want Spirit Launcher to use.
3. If a runtime is missing, click **Download** beside that option.
4. Click **Finish** when the setup is complete.

You can finish onboarding without a runtime, but RabbitMQ and simulator communication will not work until one is installed.

## Manage Spirit Versions

The main window is where you manage installed versions and monitor ongoing work.

### Main window actions

- **RabbitMQ** starts or stops the local RabbitMQ runtime.
- **Install** opens the Spirit installation dialog.
- **Download content** opens the content download dialog.
- The queue button in the toolbar opens the operation queue.
- **Refresh** reloads the installed version list.
- **Settings** opens Spirit Launcher settings.
- **Help** opens the documentation.

If a self-update is available, a banner appears near the top of the window with **What's new**, **Update now**, and **Update on close** actions.

### Version cards

Each installed Spirit version is shown as a card with actions on the right side.

- The Kongsberg logo button opens **Resource Manager** for that version.
- The instructor button opens **Instructor**.
- The Config Tool button opens **Config Tool**.
- Right-clicking the Config Tool button exposes **Open** and **Open and Connect**.
- The folder button opens a menu for **Bin x64**, **Bin x86**, **Config**, **System**, and **User** folders when they exist.
- The gear button opens **Profile settings** for that profile.
- The document button opens **Logs** for that profile in a separate window that stays open while you keep working. It shows the R7 Content Server log, the R7 instructor (3DView) log, and one log per Seaview R7 student station computer from the profile's Persistent Configuration, and follows them live. See [Profile logs](#profile-logs).
- **Close all** shuts down applications related to that version.
- **Uninstall** removes the version. This action is disabled while the version is running.

The lower queue panel shows the current operation, queue counts, completion counts, warnings, and failures. The log strip at the bottom shows the latest log message and provides an **Open Logs** button.

For launcher or setup problems, use **Open Logs** in that strip and then **Open Logs Folder** to find `launcher.log`. Copy it before restarting Spirit Launcher if you need to share it. This is separate from a profile's simulator logs.

### Profile logs

The **Logs** button on a version card opens one window per profile. Click it again to bring the existing window to the front.

- Each log is a tab. Only the selected tab is read, so large logs cost nothing while you look at another tab. Tabs for logs found automatically are marked **(R7)**.
- **Open log file...** (top of the window) opens any `.log` or `.txt` file as a new tab, for example `VisualApp.log` of an older version, or a file from a dated `VisualLogs` folder. Opened files are not remembered after the window is closed.
- Logs follow the end of the file. Scroll up or select lines to pause: the view stops moving while the application keeps writing to the file, and the status shows **Paused**. Click **Follow Latest** to catch up and resume. Scrolling back to the bottom does not resume by itself.
- **Show in Explorer** opens the log location with the file selected, or its folder when the file does not exist yet.
- Type in **Filter** to show only lines that contain the text. Use **Copy Selected** or **Copy All** to copy raw lines.
- Student station logs are named after the computer assigned to the station in the profile's Persistent Configuration (for example `PC1.log`). Stations on the same computer share one log.
- If a file does not exist yet, the tab shows **Waiting for the log file** and starts reading as soon as the application creates it.
- Resource Manager starts every application with a fresh log. The tab clears when the file is replaced. **Current run** and **Previous run** show whether the file was written since this profile's Resource Manager started. **Last modified** shows when the file was last written.
- Very large logs show the last 8 MB, and each tab keeps the latest 50,000 lines.

The files are shared by every profile on the computer, so a log can contain output from a different profile that ran earlier.

To add your own log files, add entries to `AdditionalLogSources` in `settings.json` (next to the launcher). They appear in every profile's log window; environment variables such as `%LOCALAPPDATA%` are expanded:

```json
"AdditionalLogSources": [
  { "Name": "My Tool", "Path": "%LOCALAPPDATA%\\MyTool\\logs\\tool.log" }
]
```

## Profile Settings

Open profile settings by clicking the gear button on a profile's card. The window title shows the profile name and Spirit version. Objects, Extensions, Areas, Persistent Configuration, and Seamless Sailing apply to the selected profile. **Simulator Configuration** and **Seaview R7** change files in the Spirit installation, so they affect every profile that uses it.

### Objects tab

Use this tab to choose which object folder the version should use.

- Select **None** if you do not want any object folder active.
- Select a discovered folder from the list.
- Review the compatibility text and any MIV details shown under the folder path.
- Use the refresh icon to **Re-validate** a folder.
- Use the wrench icon to **Fix incompatible content** when the folder is only partially compatible or not compatible.
- Use the folder icon to open the folder in Windows Explorer.
- Use the delete icon to remove the folder from disk.
- Click **Add Manual Folder** to register another folder manually.

The MIV value for the selected Spirit version is shown at the top of the tab and can be copied with the copy button.

### Extensions tab

This tab works like the Objects tab, but for extension folders.

- Select **None** to disable extension folder usage.
- Select a folder from the list and review its compatibility state.
- Click **Show Extension Versions** to inspect detected extension versions.
- Use the details button to inspect extension details for a folder.
- Use **Re-validate**, **Fix incompatible content**, **Open folder**, and **Delete folder** as needed.
- Click **Add Manual Folder** to add another extensions folder.

### Areas tab

Use the Areas tab to choose the active area folder.

- Select **None** to avoid using an areas folder.
- Select one of the listed folders.
- Use the folder button to open it in Explorer.
- Use the delete button to remove it.
- Click **Add Manual Folder** when you want to bring another area folder into the list.

### Simulator Configuration tab

This tab exposes the simulator configuration editor for the selected version.

- Settings are listed A–Z by display name. Use **Search settings** to find a setting by name, XML key, or description. Use the **ⓘ** button on a row to read its description and exact XML key.
- **Use setting** includes that entry in the file. For a boolean, selecting **False** is different from leaving **Use setting** unchecked.
- **Open XML** uses your **Text Editor** preference in Settings. On older installations with x86 support, choose **Open x64 XML** or **Open x86 XML** from its menu. After editing externally, use **Reload** before saving from the launcher editor.
- **Split x64 / x86** is available for other settings on older installations that have both architectures. Spirit 4 and later edit only x64.
- **Copy from another installation** previews x64 settings from a source installation. Select the changes you want and stage them, then use **Save** or **Discard**. The source and destination-only settings are kept, executable overrides are unchecked by default, and copying alone does not write the x86 file. Saving still affects every profile that uses the destination installation.
- Edit the available configuration entries directly in the editor.
- Click **Save** to write changes.
- Click **Discard** to abandon unsaved edits.
- Click **Reload** to reload values from disk.
- Click **Clear All** to stage disabling all settings in this list. Seaview R7 Additional Arguments is not affected.

If you try to close the window with unsaved simulator configuration changes, Spirit Launcher asks you to confirm before closing.

### Seaview R7 tab

- Choose the executable to use for this installation. Changing the selection applies immediately; save or discard any pending XML edits first.
- **R7 launch arguments** starts collapsed each time you open Profile Settings. It stays expanded or collapsed as you switch tabs within that window. The header stays visible while you scroll through installed versions, and collapsing it keeps your draft.
- Expand the section to edit the x64 command line. The text box grows when there's room and shrinks in shorter windows to leave space for the version list. **Find in arguments** locates existing text; use Enter or the arrow buttons to move between matches. **R7 examples** can add an example argument to the draft or copy reference XML without applying it. Clearing **Use setting** and saving removes the x64 arguments from XML. Legacy x86 argument text is left unchanged.
- For newer R7 builds, **R7 examples** includes overscan, binoculars, the overlay service, ship splash effects, water collision, dynamic wind, and Kelvin waves. If you add the overlay URL, replace the example host and `visualSystemResourceId` with the values for your installation before saving.
- For an R7 build using UE 5.8, **R7 examples** offers **Everyday performance trace** (a trace folder with dated, per-node files) and **Memory Insights** (a `.utrace` filename and the Unreal startup flags). Choose one, add it to the draft, and edit the example path before saving. If one of its flags is already present, the launcher identifies it and leaves the draft unchanged. Adding `memory` to the everyday R7 channels does not initialize Memory Insights.
- **Save**, **Discard**, and **Reload** work on the shared XML draft, not just the current tab. **Reload** asks before replacing unsaved changes with what's on disk. Saving affects every profile using the Spirit installation.

![Seaview R7 tab with the R7 launch arguments editor expanded above the version list](images/seaview-r7-arguments.png)

### Refresh and full rescan

- **Refresh** follows the active tab. On **Objects**, **Extensions**, or **Areas**, it checks content and reuses information for unchanged files. On **Simulator Configuration** or **Seaview R7**, it reloads the shared XML and asks before discarding unsaved edits.
- **Full rescan** is available from any tab and rereads Objects, Extensions, and Areas from disk. Use it when a normal refresh doesn't pick up content changes. It doesn't discard unsaved XML edits.

## Download Spirit

Use the **Install** button on the main window to open the installer dialog for **Spirit**, **Seaview R7**, or **K-Sim Prerequisites**.

1. Click **Install**.
2. Select the tab for the installer you want to run.
3. Enter the **Branch** to install from.
4. Optionally enter a specific **Version**. Leave it empty, or use `latest`, to install the newest available version from that branch.
5. Click **Install** for the selected tab.
6. Monitor progress from the queue panel in the main window.

The installer dialog is pre-filled from Spirit Launcher settings, so the default branch and version usually already match your normal install flow. The branch always maps to `-b`. A specific version adds `-p`, while an empty version or `latest` downloads the newest available package for that branch.

- **Spirit** uses the existing simulator installer flow.
- **Seaview R7** downloads the Seaview installer package, runs it silently with no UI shown to the user, and removes the temporary files.
- **K-Sim Prerequisites** downloads the prerequisites installer executable, starts it with `/z /v /noreboot`, and removes the temporary files.

## Download Content

Use the **Download content** button on the main window to open the content download dialog.

### Basic workflow

1. Select a content tab: **Objects**, **Areas**, or **Extensions**.
2. Choose an **Installation Profile** if the selected download needs one.
3. Choose the source and verify the destination.
4. Click **Download** to queue the work, or **Download and Close** to queue it and close the window. The footer shows what's still needed or what was queued.

### Objects

Choose **Simulator objects** for content used by Spirit, **Seaview R7 models** for visual models used by Seaview R7, or **Both** to queue two downloads using the same product codes. Simulator objects use an installation profile and download to a **Simulator folder**. R7-only downloads do not use the installation profile, but **Release Channel** still applies. Select an existing **R7 collection folder** or choose a new one. In **Both**, the collection appears directly below the product-code source. Check both destination paths before queuing the downloads.

Choose how to supply the product codes:

- **Saved list** — select a known `.txt` file. Use **New list** or **Edit list** beside it. Built-in lists are read-only.
- **Other text file** — browse to a `.txt` file with one product code per line.
- **Enter codes** — type or paste space-separated product codes.
- **From folder** — use immediate subfolder names as product codes. No files are copied.
- **From exercise** — read product codes from a `.kgexc.recovery` exercise file.

The **Simulator folder** card shows the destination and download options together. Choose a custom branch, a model dependency level (**None**, **Required**, **Recommended**, or **Optional**), or extra content such as web instruments, Docs and DocData. You can also match by Spirit version instead of the profile's Model Interface Version (MIV). These options do not affect R7 downloads.

### Update existing objects

1. In **Download Content → Objects**, choose **Update existing objects**. Switching tasks keeps your download choices.
2. Choose a **Release Channel** and select the simulator objects folder or Seaview R7 collection you want to check. Click **Check for updates** on its card. Checking does not download or change files.
3. If newer models are found, review **Details**, then select **Update N models** and confirm. This queues updates for all the newer models found by that check. An update replaces the affected model files, so keep a copy of any local changes you want to preserve.

![Update existing objects task showing separate check buttons for the simulator folder and the Seaview R7 collection](images/update-existing-objects.png)

### Areas

Areas support four source modes:

- **From Existing File**.
- **Browse File**.
- **Manual Input**.
- **From Exercise**.

Areas use a simpler form, with an optional destination folder name and no extra recursive or documentation options.

### Extensions

Extensions support four source modes:

- **From Existing File**.
- **Browse File**.
- **Manual Input**.
- **By Category**.

When using **Manual Input**, choose whether to enter the extension **By Name** or **By Product Code**. When using **By Category**, select one or more of:

- **Delivery Extensions**.
- **System Extensions**.
- **Project Extensions**.

Extensions also support **Use custom branch (non-master)** with a branch name field.

### Existing files and defaults

The existing-file dropdowns combine:

- User-managed `.txt` files from the configured content root.
- Built-in default files shipped with Spirit Launcher, shown with a `[Default]` prefix.

When you confirm the dialog, Spirit Launcher places the download request into the operation queue and processes it from the main window.

## Spirit Launcher Settings

Open the application settings from the gear button in the main window toolbar.

### Docker Settings

- Choose **Docker Desktop** or **Rancher Desktop** as the active runtime.
- Adjust **Startup Timeout (seconds)**.

### RabbitMQ Settings

- Edit the RabbitMQ **Username**.
- Edit the RabbitMQ **Password**.

### Resource Manager Settings

- Toggle **Enable local when starting**.
- Toggle **Enable server when starting**.
- Toggle **Start in the background**.

### Download Settings

- Set the **Download Directory** with the text box or **Browse** button.
- Set the **Default Branch** used by the install dialog.
- Set the **Default Version** used by the install dialog.
- Toggle **Delete installer files after installation**.
- Click **Clear Download Cache** to remove cached install files.

### Installation Settings

- Toggle **Add desktop icons** for newly installed Spirit versions.

### Update Settings

- Toggle **Check for updates on startup**.

### Content Management

- Set the shared **Content Root Folder** with the text box or **Browse** button.

Click **Save** to persist changes or **Cancel** to leave the current settings unchanged.
