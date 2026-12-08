# Release Notes

## 2.16.4

### Fixed

- Right-clicking Config Tool opens the **Open** and **Open and Connect** menu, including after refreshing profiles.

## 2.16.3

### Fixed

- The launcher stays usable when it can't connect. If a check or download can't finish, you'll see what happened and when to try again. A failed area download no longer shows as successful.
- Small collapsible bar fix.

## 2.16.2

### Fixed

- **Seaview R7 launch arguments** start collapsed, stay as you left them while you switch tabs, and open in a larger editor when there's room.
- **Updated Seaview R7 examples.** The picker is now sorted A–Z. It and the copyable XML show the new overscan, binoculars, overlay, and ship splash options, plus the updated water collision, dynamic wind, and Kelvin wave switches. Your saved arguments stay unchanged.

## 2.16.1

### Fixed

- **Find more models in all-models downloads.** In Download Content, you can choose to include restricted or in-development models when downloading simulator objects or R7 models.
- **Reach Seaview R7 arguments while browsing versions.** The editor opens at the top of the Seaview R7 tab. Make it taller for long command lines, or collapse it to see more versions without losing your edits.
- **Examples for Seaview R7.** Add an everyday performance trace or a Memory Insights capture from **R7 examples**.

## 2.16.0

### Added

- **Find the latest launcher log even if setup gets stuck.** Use Open Logs Folder in setup or in the log viewer. Starting the launcher again replaces the previous log, so copy it first if you need to share it.
- **Info button on profile cards.** See the Seaview R7 version and configuration file a profile uses.
- **Delete folders from Seamless Sailing.** Tilesets, AtoNs and models have a Delete button that shows what will happen first. Linked folders are only unlinked, never deleted.
- **Find Seaview R7 arguments on the Seaview R7 tab.** Edit the arguments next to the executable choice. Other Simulator Configuration settings are now listed A–Z. Saving XML still applies to both tabs.
- **Update R7 models in a collection.** Under **Download Content → Objects → Update existing objects**, pick an R7 collection and use **Check for updates** to see which models have a newer R7 version. Updates run in the queue, check free disk space first, and can be cancelled. Each model is checked before replacement. Downloads into the same collection are unavailable while it updates.
- **Update simulator objects.** Under **Download Content → Objects → Update existing objects**, pick a simulator objects folder to check for newer builds. Like R7 updates, this runs in the queue and checks each model before replacing it. Simulator model folders are replaced as a whole, so updates overwrite local changes.
- **Copy Simulator Configuration settings from another installation.** Preview the x64 differences, choose what to copy, and save when ready. The source installation stays untouched.
- **Easier Simulator Configuration editing.** A compact toolbar keeps search and **Open XML** visible, and the info buttons explain individual settings. Seaview R7 arguments have a full-width editor with **Find** and **R7 examples**, and you can view and edit the gRPC recording folder. Spirit 4 and later show only x64 configuration. Older installations keep their split editor for other settings, and existing x86 R7 arguments are left untouched.
- **Clearer object downloads.** See the difference between simulator objects and Seaview R7 models, check both destinations before downloading, and get help with the simulator options.

### Fixed

- **Clearer K-Sim Connect setup.** See the installed version and sign-in status together. Setup only offers an update when a newer version is confirmed and checks again after the installer finishes.
- **Safer folder migration during setup.** The wizard catches unsafe destinations before moving anything, explains what went wrong, and keeps the navigation and retry buttons visible while you scroll through the results.
- **One Refresh for every settings tab.** Refresh follows the active tab. **Full rescan** rereads Objects, Extensions, and Areas without discarding pending XML edits.
- **Seamless Sailing problems no longer stop you from launching.** You get a small warning on the profile and Resource Manager still starts.
- **Failed downloads are easier to spot.** They show in red and say "Completed with failures".
- **Installations update right away** when each install or uninstall finishes, not at the end of the queue.
- **Seamless Sailing settings no longer freezes** while it checks your folders.
- **More reliable content checks.** Missing folders stay listed as unavailable, "None" is remembered, one bad folder no longer breaks the whole check, and the check no longer gets stuck.
- **Clearer message for broken folder links.** It tells you where the link points.
- **Safer content folder changes.** Settings checks folders you choose with Browse and shows any warning next to the folder field. Save checks again before applying the change. Your existing content isn't moved.
- **R7 model collections list is tidier.** Download Content only offers real collections from your models folder.
- General fixes and improvements.

## 2.15.1

### Fix

- **Clearer queue summary.** The banner after a queue finishes now names the operation and result, for example "Object download finished with warnings" with the number of deployments that succeeded or failed. With several operations it counts operations separately, and a View queue button opens the queue for details.
- **Clearer Seamless Sailing folder guidance.** The Seamless Sailing tab shows the expected tilesets, models, and atons folder layout. If a selected model or AtoN folder contains the tileset, the launcher now warns about the loop and lets you start anyway instead of refusing to launch.
- **Resource Manager can start during an R7 download.** Launching Resource Manager is no longer blocked while R7 models are downloading. A notice explains that some models may be unavailable until the download finishes.

## 2.15.0

### Added

- **Live logs for each profile.** The new Logs button on every profile opens a separate window that stays open while you work. Follow the Content Server, instructor (3DView), and Seaview R7 student station logs live (tabs are marked R7), with a filter, copy, and clear status for missing, replaced, or previous-run files and the file's last modified time. Scrolling up or selecting lines pauses the view so it stays still while the application keeps writing; Follow Latest catches up. Show in Explorer opens the log location with the file selected. Open log file... adds any log, such as an older version's VisualApp.log, as a new tab. Extra log files can also be added in settings.json.

### Changed

- **Downloads no longer wait for installs.** Installer downloads now run while another install or uninstall is in progress. Finished downloads wait in the queue and install in order.
- **Slightly smaller action icons on profile cards.** The action buttons are more compact, with Resource Manager kept slightly larger.
- **Simpler Seamless Sailing settings.** Profile settings now offer only tileset, AtoN, and model selections. Resource Manager launch applies the selected AtoN and model symlinks without inspecting Content Server settings or changing its content path. The Content Server picker, configuration summary, and missing-server launch prompts have been removed.

## 2.14.0

### Added

- **Seamless Sailing tab in Version Settings.** Choose a tileset, AtoN source, model collection, and Content Server for each profile, with a preview of the content path used at the next launch.
- **Organize R7 models into collections.** Download into an existing collection or create one named after your source file, folder, or exercise. Choose which model collection each profile uses in Seamless Sailing, with a model-folder count and warnings for missing or empty content. See the tileset's current model and AtoN sources separately from your profile's saved choices.
- **Apply Seamless Sailing choices at launch.** Resource Manager links your chosen model and AtoN collections into the tileset and updates the chosen Content Server's content path. Leave unchanged preserves the existing setup. Configuration changes keep a backup; existing real content folders are never replaced.

### Fixed

- **Clearer Content Server settings.** See the current content path and the path planned for the next launch. Server selection stays stable, and configurations without a Content Server no longer leave a large empty gap.
- General fixes and improvements, including clearer download outcomes, compact status messages, and a brief dismissible confirmation showing how many operations completed successfully.

## 2.13.2

### Added

- **Launch multiple Custom Builds.** Add exact executable folders (for example, `D:\dev\NemoDory\bin\x64d`) under Settings > Custom Builds to use builds from different branches alongside installed versions, with separate profiles and the same content checks and launch controls. Builds display their version like installed versions, without an automatic path label. An existing development build setting is carried over automatically. Removing an entry removes its launcher profiles, not its files; custom builds cannot be uninstalled by the launcher.

## 2.13.0

### Added

- **Reuse recent installer choices.** Each Install Spirit and Tools tab remembers five recent branch, version, and release-channel combinations. Select one to fill the fields, then choose when to download or install.
- **Check the latest build before downloading.** Use Check latest in any installer tab to see the newest available version for the selected branch and release channel, without changing your entered version or downloading an installer. If no build matches, the message highlights the branch and channel and suggests what to try next, separately from connection errors.
- **See who uses shared content.** Objects, Extensions, and Persistent Configuration show which profiles use each folder or file. The list updates when you change your selection.
- **Configuration timestamps.** Persistent Configuration shows when each shared file was last modified. Refresh the list to pick up external edits.
- **Download Spirit while Resource Manager is running.** Download now and choose when to install from a main-window notice. Downloaded installers are remembered after restarting the launcher, do not block other downloads, and are kept if installation fails. Review them to install, open the download folder, or remove a download. Installing while Resource Manager is running asks you to choose **Keep for later** or **Install anyway**; closing Resource Manager does not automatically start a deferred installation.

### Changed

- **Less waiting at startup.** Installed versions appear while content checks run in the background. Launching Resource Manager waits for those checks to finish.
- **Fewer repeated content scans.** Unchanged content checks are reused between launches, and opening Version Settings reuses the startup scan. Refresh All still runs a fresh scan.
- **Clearer configuration creation.** Choose a template, copy an existing configuration, or import a file, with explanations when a source is unavailable. The dialog also fits smaller screens better.

### Fixed

- **Uninstall lists no longer show hidden installer components.** Spirit, Seaview, and Content Server omit internal packages managed by a parent installer, preventing extra entries such as Seaview's bundled MSI.
- **Seaview R7 EXE installers work too.** Downloads packaged as a WiX EXE now install instead of failing with “No MSI installer found.” Older MSI packages still work.
- **Missing configurations no longer silently switch to Default.** Affected profiles show a small amber warning button beside the version. Click it to open Persistent Configuration. Resource Manager won't launch until you restore the file, choose a replacement, or select Default.
- **Installer errors are easier to troubleshoot.** Failed MSI installs show the Windows error description and the path to a detailed log, kept even after installer cleanup.
- **Downloaded-installer dialog polish.** The Close button label is centered, and pending-install queue messages use normal hyphens.

## 2.12.0

### Changed

- The log viewer handles large logs better and updates automatically. Refresh and Auto-Refresh are no longer needed.
- Scroll up to read older logs without being pulled back down. Click Follow Latest to return to new entries.
- Drag to select text within a log entry, or use Shift/Ctrl+click to select several entries. Copy Selected and Copy All are also available.

### Fixed

- Clicking another Resource Manager launch button now shows the “already running” warning instead of being disabled.
- Error popups now open over the launcher, even after moving it to another screen.

## 2.11.0

### Added

- **Pick your own text editor.** Settings > General has a new Text editor option with Browse. Config files open in it. Leave it empty and Notepad++ or Notepad is used like before.
- **Heads-up before Spirit setup closes other running instances** If Resource Manager is running, installing or uninstalling Spirit will ask for permission. Warning can be disabled under Settings > General.

### Changed

- **Content Server doesn't need a container runtime anymore.** Installing or uninstalling it no longer checks if Docker or Rancher Desktop is running (follows the new CS 1.1.2 implementation).
- **You can tell when there's more to scroll.** The scrollbar stays visible and the top or bottom edge fades when there's more content.
- **Bigger windows can be resized.** Download Content and Settings are resizable now, and the larger windows can't shrink below the main window's size.
- **Refresh All no longer sits on top of the tabs** in Content Management.

### Fixed

- **Windows no longer open off-screen with display scaling above 100%.** Download Content and other big windows now fit the screen.
- **A failed uninstall no longer wipes the install folder.** If the Windows Installer uninstall fails, you get the exit code and the files stay where they are.
- **Locked or read-only files no longer break the cleanup after an uninstall.** It retries and clears read-only flags.
- **Content Server uninstall tells you to close it first.** If it's running, its entry in the Uninstall dialog is disabled with "Cannot uninstall while Content Server is running."
- **The Seaview uninstall tab only lists K-Sim Seaview R7.** Other installed apps that just mention SeaviewR7 in their name are no longer shown.
- **Running Seaview or Content Server only blocks its own version.** The other installed versions stay available to uninstall.

## 2.10.0

### Added

- **Import configuration files in Version Settings.** Add Configuration now has a large dashed drop area with a centered upload icon: click anywhere in the field to select an XML file, or drop a file into the dialog, including from Explorer while Spirit Launcher runs as administrator. The imported copy is saved under `Configuration/<name>/<name>.xml` in the content root, with its description retained.
- **Open configuration folders.** Every configuration now has an Open folder button, including Default. For K-Sim, Default opens the version-specific Config folder when it contains `PersistentConfigFile.xml`, otherwise the shared Config folder.

## 2.9.0

### Added

- **KC authentication banner.** The main window now offers Login and Verify login actions when KC authentication is required. Successful login automatically resumes waiting KC operations; Verify login remains available for signing in outside Spirit Launcher.
- **Running simulators are detected automatically.** Spirit Launcher now detects Resource Managers started outside the app, including after restarting the launcher, and keeps checking while open. The running profile is matched by installation and mapped object, area, and extension folders; ties use the first best match. Launches from Spirit Launcher keep the selected profile marked as running.

### Fixed

- **Content Download buttons enable after profile selection.** Both Download actions now refresh when an installation profile is selected or cleared. Incomplete input is reported when starting a download.
- **Queue feedback appears immediately.** Installations, uninstalls, content downloads, repairs, and retries now show queued work before preparation or container checks begin. Content preparation stays visible, and repeated Download clicks are blocked while a request is being prepared.
- **Version loading stays visible with long lists.** The loading indicator now stays centered in the available window area as the window is resized. The version list and its scrollbar appear only after loading finishes.

## 2.8.0

### Added

- **Install and uninstall Content Server** The Download dialog now has a Content Server tab. Same for The Uninstall dialog.
- **Container environment check before Content Server install or uninstall.** Spirit Launcher now confirms the container runtime is running before queuing a Content Server install or uninstall.
- CS can be easly removed in the future when it gets merged with Nemo installer.

## 2.6.0

### Added

- **Settings are easier to navigate.** The Settings dialog now groups related options into General, Runtime, Downloads, and Content tabs with a wider card-based layout and fixed Save and Cancel actions, reducing scrolling and making each category easier to scan.
- **Optional installed-version check before downloads.** Spirit Launcher now uses the selected branch and version in a kc what-if check before downloading Spirit, Seaview R7, or K-Sim Prerequisites. When the pipeline version is already installed, you can skip it or install anyway; the check is enabled by default and can be disabled in Settings.
- **Clear logs from the log viewer.** The Application Logs window now has a Clear Logs button that removes all current log entries.
- **Release channels for every download.** Spirit, prerequisites, Seaview R7, objects, extensions, areas, and content repairs can now target Release, Pre-release, or All. Settings can choose a fixed default or remember the most recently used channel.
- **Startup update notifications for the kc CLI.** Spirit Launcher now compares the installed kc file version with the latest `KSIM-CLI` pipeline and offers **Update now** or **Update on close** alongside any available Spirit Launcher update.

### Fixed

- **Missing content folders can now be removed cleanly from Version Settings.** Deleting an object, extension, or area entry whose folder was already deleted outside Spirit Launcher removes the entry without showing a Folder Not Found error.
- **Onboarding now detects a newly installed kc CLI when you select Re-check.** Spirit Launcher reloads the current machine and user `PATH` values so you no longer need to restart it after installing the CLI.
- **Configuration names now accept periods and other valid Windows filename characters.** The Add and Rename dialogs show invalid-character errors immediately and disable saving until the name is valid.
- **kc CLI updates now run and wait for setup correctly.** Spirit Launcher no longer redirects the command output, which previously caused `kc update` to reject the update attempt, and now tracks the spawned K-Sim Connect CLI setup process until installation finishes.

## 2.5.1

### Fixed

- **Downloading a specific version no longer reports it as already installed based on the branch's latest.** The already-installed check now compares against the version you actually picked instead of always looking up the latest version on the branch.
- **Rancher Desktop installation works with the renamed K-Sim container runtime package.** Spirit Launcher now downloads `KSIM_CONTAINERRUNTIME` through kc instead of the retired Ocean prerequisites package.

## 2.5.0

### Added

- **Copy to clipboard buttons for versions and folder paths.** A small copy icon now sits next to values for quick copy and paste in case more details are needed to debug, like the version number on the main page, the MIV and root folder paths in the Objects and Extensions tabs, the folder path and extension name in the Extension Versions dialog, and the version and executable path in the Seaview R7 tab.

### Fixed

- **Pin the rabbit mq.** Use Rabbit MQ image version that works with all spirit version.

## 2.4.1

### Added

- **Warning before reinstalling an already downloaded version.** Starting a Spirit or Seaview R7 download now checks if that exact version is already installed. If it is, you get asked to confirm before it queues the reinstall, instead of just downloading it again without asking.

### Fixed

- **Version lists now sort newest first everywhere.** The Uninstall dialog's Spirit and Seaview tabs, the Seaview R7 version override tab, and the Download Content version picker all sort versions newest first now, and they do it the same way. Versions with a custom suffix, like `2.2.2-testing`, are grouped and ordered correctly under their base version instead of sometimes ending up out of order.
- **Custom named Seaview R7 versions no longer disappear from the override tab.** Installed Seaview R7 versions with a version string that is not in the standard format are now shown in the Seaview R7 version override tab instead of being quietly left out, and picking a default version for them no longer risks an error.

## 2.4.0

### Added

- **Option to download objects by version instead of MIV** — Download Content's Objects tab now has a "Use version (-v) instead of MIV" checkbox (off by default) that switches the object download command to use the Spirit version (e.g. `-v 3.11.210` or `-v 3.11.210-testing.1`) instead of `--miv`. Settings has a matching "Use version instead of MIV by default" option to change the default for new downloads.

### Fixed

- **Pasted branch/version whitespace no longer breaks installs** — Pasting a branch or version value with leading/trailing spaces into the Install dialog or Download Content's custom branch fields is now automatically trimmed, and the value is trimmed again before the install/download command runs.
- **Configuration file list validated by content, not just name** — The Configuration tab's list of available configuration files now opens each XML file and confirms it has a `ConfigDataSet` root element in the Spirit config namespace, instead of only filtering by file name and folder.
- **Download Content destination folder now reflects profile changes without restarting** — Changing a profile's Object/Extensions/Areas folder mapping in Content Management and then opening Download Content for that profile now shows the updated destination immediately, instead of the old value until the app was restarted.
- **Generated Objects/Extensions destination names include version info again** — When a profile has no folder mapped ("None"), the auto-generated destination folder name is now `Objects_<MIV>` for objects and `Extensions_<hash>` for extensions, matching the version/extension-set actually being downloaded, instead of the plain `Objects`/`Extensions` name.

## 2.3.0

### Added

- **Extension picker for downloads** — The Extensions tab in Download Content now has a searchable extensions picker backed by the kc extension catalog, so you can filter by extension name or product code, select the displayed results in bulk, and see a short summary of the chosen extensions before queuing the download.

![Pick extensions to download](images/pick-extensions-to-download.png)

## 2.2.0

Updated: 2026-06-07

### Added

- **Parallel content downloads** — Settings now includes an option to keep the queue fully serial or allow parallel content downloads with a user-defined download limit. Default enabled with 3 content downloads and 1 install or uninstall in parallel.

![parallel downlaods](images/parallel-download.png)

- **Download source from existing folder** — The Download of areas and objects can download lists directly from the immediate subfolder names in another selected folder.

![download-source-folder](images/download-source-folder.png)

- **Installation profiles for one Spirit install** — The main version list can now show multiple installation profiles for the same installed Spirit version, so you can duplicate a profile for different customers or setups, rename profiles, and keep separate content selections per profile.

![Multiple profiles](images/multiple-profiles.png)

- **Pinned installation profiles** — Installation profiles now support pinning from the three-dots menu. Pinned profiles show a pin badge on the card and stay at the top of the profile list for that Spirit install while keeping the existing sort order inside pinned and unpinned groups.

![Multiple profiles](images/pinned-profiles.png)

- **Profile-specific configuration launch files** — Version Settings now includes a **Configuration** tab where each installation profile can choose its own configuration file. Spirit Launcher now finds configuration XML files recursively under the shared `Configuration` folder, starts Resource Manager with the selected file path directly, and lets you save a short description for each configuration.The **Configuration** tab also adds an **Add Configuration** flow that can create a new file from the installed K-Sim template when available or copy from an existing shared or installed `PersistentConfigFile.xml` source.

![configuration selection](images/profile-configuration-settering.png)

- **Custom names for installed versions** — The main version list now lets you click a version label to add or edit a custom name inline. Named versions show the custom name above the original version text, and your custom names are saved between app restarts.

![named versions](images/named-versions.png)

- **Editable content folder name and description** — Profile Settings now lets you rename object, extension, and area folders directly from their tabs and save an optional description.

![alt text](images/editable-object-name-and-details.png)

### Fixed

- **Profile-scoped running controls** — When one installation profile is running, the launcher now keeps the terminate spinner and active launch controls on that profile only. All other profiles in the launcher have Resource Manager, Instructor, Config Tool, and Close All disabled until the active profile stops running.

## 2.1.0

Updated: 2026-06-01

### Added

- **Manage content files from downloads** — The Download Content dialog now adds **New** and **Edit** actions beside existing Objects, Extensions, and Areas file selections. You can create new user-managed content lists, optionally copy from an existing file, and edit user files directly in Notepad++ or Notepad while shipped default files remain read-only.
- **Centralized uninstall dialog** — Removed the per-version uninstall action from the home screen and added a top-level **Uninstall** toolbar button that opens a tabbed dialog for batch uninstalling installed versions.
- **Seaview uninstall support** — The uninstall dialog now includes a **Seaview** tab that finds installed `SeaviewR7` versions from the Windows uninstall registry and queues their silent uninstall commands alongside Spirit uninstall jobs.
- **Seaview R7 version override tab** — Version Settings now includes a **Seaview R7** tab that shows the default version resolved from `SpiritApplicationVersions.json`, lists installed Seaview R7 versions, and lets you switch the executable override for both x64 and x86 simulator configuration files without opening the raw XML editor.
- **Tabbed content downloads** — The Download Content dialog now uses separate **Objects**, **Extensions**, and **Areas** tabs with the version selector above the tabs, fixed-size modal layout, and both **Download** and **Download and Close** actions that queue only the active tab.
- **Area chart type option** — Area downloads now include a **Chart type** choice with **Default**, **Standard**, and **Native**. Standard and Native add the matching `-ct` argument to the kc area download command.
- **Installer tabs for Seaview and prerequisites** — The main install dialog now includes separate tabs for **Spirit**, **Seaview R7**, and **K-Sim Prerequisites**. Seaview downloads now run silently with no installer UI, prerequisites downloads start the downloaded executable with `/z /v /noreboot`, and both clean up their temporary download files afterward.
- **Documentation web page** — Added user documentation and release notes available though github pages.
- **In-app documentation links** — The main window now includes a toolbar help button and a **What's new** action in the update banner that open documentation URLs.
- **Seaview R7 object download queue entries** — Object downloads can now queue Seaview R7 model downloads as separate entries, including an option to download only Seaview R7 models for the selected product codes. Seaview R7 model downloads now target `ContentServer\models`, and Spirit Launcher creates that folder automatically when setting up the content root.
- **Onboarding and quick-start docs** — Added published DocFX pages for onboarding and quick start, and the onboarding wizard now includes a **Help** button on every step that opens the onboarding guide directly.

### Fixed

- **Streamlined onboarding content migration** — The onboarding flow no longer lets you skip migrating existing system content folders after choosing a content root, and starting the migration now runs immediately without an extra confirmation popup. You must complete the migration step before continuing so symlink setup can succeed.

## 2.0.0

Released: 2026-05-24

### Added

- **Startup self-update banner** — Spirit Launcher now checks for a newer `spiritlauncher` pipeline after the main window opens, compares it to the running app version, and shows an inline update banner when a newer version is available.
- **Queue-aware self-update actions** — The new **Update now** and **Update on close** flows wait for queued operations to finish before downloading the MSI, keep the status inline in the main window, and launch the installer in visible passive mode immediately or on application close.

### Changed

- **Configurable startup update checks** — Settings now includes an **Update Settings** section with a **Check for updates on startup** toggle. It defaults to enabled for new and existing installs, and the choice is saved in `settings.json`.

## 1.12.1

Released: 2026-05-21

### Changed

- **More compact Simulator Configuration tab** — Reduced spacing and control density in the Simulator Configuration editor so more settings are visible at once.
- **Simulator Configuration search** — Added a live search box that filters settings by name, XML name, and description while typing.
- **Footer action layout** — Moved Simulator Configuration Save, Discard, and Reload actions into the shared footer next to Close, and only show them while the Simulator Configuration tab is active.
- **Cleaner top section** — Removed the x64/x86 file status text from the top of the Simulator Configuration tab and kept only the split-edit toggle plus search field.

## 1.12.0

Released: 2026-05-21

### Added

- **Simulator Configuration editor tab** — Version Settings now includes a metadata-driven **Simulator Configuration** tab that loads x64 and x86 `SimulatorConfiguration.xml` files, shows known settings with descriptions, and lets users edit them without opening an external text editor.
- **Combined and separate architecture editing** — The editor starts in combined mode when x64 and x86 configuration content matches, automatically switches to separate mode when the files differ, and asks whether to use x64, use x86, or stay separated when merging back to combined mode.
- **Editable definition catalog** — Simulator Configuration option metadata now lives in `Assets/simulatorconfiguration_editor/SimulatorConfigurationDefinitions.json`, so new settings, labels, descriptions, value types, and nested list entries can be added without changing the parser.
- **Unknown XML fallback** — XML settings found in real `SimulatorConfiguration.xml` files but missing from the metadata catalog are still shown in the editor using their raw XML name and can be toggled on or off while preserving their existing XML payload.

## 1.11.0

Released: 2026-05-15

### Added

- **Model download warnings** — Object downloads now compare requested product codes with the models reported by `kc` and keep a warning item in the operation queue when requested codes were not found, or when `kc` reports partially successful or failed deployment downloads. The main queue summary and details popup show the warning details.

## 1.10.1

Released: 2026-05-14

### Fixed

- **Content downloads reuse mapped folders** — Downloading Objects, Areas, or Extensions for a selected Spirit version now targets that version's selected mapped content folder when the optional destination field is empty, only falling back to generated folder names when no mapped folder is selected.
- **Content download destination logging** — Download requests now re-read the latest saved folder mapping for the selected version and log whether the destination came from manual input, the selected version mapping, or a generated folder name.
- **Fresh mapped folder changes** — Changing a version's Object, Extensions, or Area folder in Content Management now immediately updates the shared version state and queued downloads re-check the saved mapping before running.

## 1.10.0

Released: 2026-04-30

### Fixed

- **Active Spirit version detection for both product names** — `SpiritService` now recognizes installed Spirit versions registered as either `Kongsberg K-Sim Simulator` or `Kongsberg Maritime K-Sim Simulator` when resolving the active Resource Manager startup target.

## 1.9.2

Released: 2026-04-29

### Fixed

- **Higher-contrast running and compatibility states** — Improved the visibility of the running-version highlight and strengthened the compatible/incompatible color cues in content management and extension compatibility views.

## 1.9.1

Released: 2026-04-27

### Added

- **Areas download from exercise file** — The Download Content dialog now includes a **From Exercise** option for Areas that reads `ExerciseAreas.Areas[]` from a `.kgexc.recovery` file and reuses the existing manual area download flow.

## 1.9.0

Released: 2026-04-26

### Added

- **Objects download from exercise file** — The Download Content dialog now includes a **From Exercise** option for Objects that lets users browse to a `.kgexc.recovery` file, extract unique `DynamicObjects[].TypeId` model codes, and reuse the existing manual object download flow.
- **Version-aware exercise picker default** — The exercise-file picker now defaults to `C:\ProgramData\Kongsberg\KSim\Exercise` for KSim versions and `C:\ProgramData\Kongsberg\Nemo\Exercise` for Nemo versions when those folders exist.

## 1.8.0

Released: 2026-04-14

### Changed

- **Modern dark UI overhaul** — Switched to a polished dark theme (`#1E1E2E` background) with consistent styling across all windows and dialogs.
- **Rounded corners** — All buttons (CornerRadius 6), cards (CornerRadius 8–10), text inputs, combo boxes, and content folder items now use rounded corners for a modern feel.
- **Card-style version list** — Version items in the main window now render as rounded cards with improved padding and spacing.
- **Refined toolbar and status bar** — Top toolbar and bottom log bar use a unified dark surface color (`#252536`) with subtle border separators.
- **Better typography** — Section headers use a lighter foreground (`#E0E0F0`), subtle text uses muted tones (`#8888AA`), and monospace areas use Cascadia Code font.
- **Global style classes** — Added reusable `.card`, `.toolbar`, `.statusbar`, `.sectionHeader`, `.subtle`, `.accent`, and `.danger` style classes in App.axaml for consistency.
- **Consistent dialog styling** — All dialogs (Settings, Download, Content Management, Confirmation, Extension Versions, Operation Queue, Download Queue, etc.) updated with matching dark theme, spacing, and rounded elements.

## 1.7.5

Released: 2026-03-18

### Fixed

- **Installer location** — Changed installation location to avoid Kongsberg IT issues.

## 1.7.4

Released: 2026-03-18

### Fixed

- **Settings file save errors under concurrent load** — `SettingsService` is now a singleton (`SettingsService.Instance`) shared across all ViewModels, eliminating lost-write races from independent instances each holding their own stale in-memory copy.
- **Concurrent `File.WriteAllText` during startup** — All writes in `Save()` are now protected by a `lock`, preventing `IOException` (file in use) when multiple threads attempted to write simultaneously.
- **Excessive settings file writes during version loading** — The parallel MIV calculation tasks (up to 5 concurrent) no longer each write to `settings.json` individually. All metadata caches are now accumulated in memory and flushed to disk in a single write after all tasks finish.

## 1.7.3

Released: 2026-03-17

### Added

- **Fix button in symlink conflict dialog** — When launching a Spirit version and a real (non-symlink) Object, Extensions, or Area folder is found blocking symlink creation, the warning dialog now shows a **Fix** button in addition to the existing "Start Anyway" and "Cancel" options.
  - **Empty folders**: Deleted in-place.
  - **Non-empty folders**: Migrated to the appropriate subfolder under the configured content root (same logic as onboarding migration: Objects get MIV suffix, Extensions get KSim/Nemo suffix, Areas keep original name).
  - After a successful fix the Resource Manager starts automatically.
  - On partial failure an error is shown and "Start Anyway" is offered.

### Changed

- **Smarter conflict detection before launching** — `SymlinkService.ValidateSymlinkPreconditions()` now checks only the folders that would actually receive a symlink. If Object, Extensions, or Area content is set to "None" (or not configured), the corresponding system folder is no longer reported as a conflict, eliminating false-positive warnings.

## 1.7.2

Released: 2026-03-17

### Fixed

- **No warning when content is not configured** — Launching Resource Manager for a Spirit version that has no content settings saved (not even "None") no longer shows a dialog warning about unselected Object / Extensions / Area folders. The launch proceeds silently; symlinks are left absent or cleared. Warnings still appear for real issues: missing system folder, conflicting real directories, and missing previously-configured paths.
- **Settings dialog no longer auto-selects content** — Opening version settings (Content Management window) no longer auto-picks a compatible folder when the current selection is empty. The dialog now strictly reflects the saved state. Users must explicitly choose a folder.
- **Auto-select restricted to first-seen versions** — Compatible folder auto-selection now happens only once, the first time this app discovers a Spirit version (no prior settings entry). The selection is immediately persisted so subsequent app restarts and settings opens leave it unchanged. Versions that already have a settings entry (including explicit "None") are never changed automatically.

## 1.7.1

Released: 2026-03-08

### Added

- **System folder pre-flight check** — New Step 3 in onboarding wizard (between Content Root and Docker Runtime) that detects non-symlink Object, Extensions, and Area folders in `C:\ProgramData\Kongsberg\KSim\System` and `C:\ProgramData\Kongsberg\Nemo\System` directories. Prevents conflicts when creating symlinks during version activation.
  - **Detection**: Automatically scans both KSim and Nemo system directories when entering Step 3. Only flags real folders; existing symlinks are considered clean.
  - **Migration**: Offers automatic migration of detected folders to the content root with proper naming conventions (Objects get MIV appended, Extensions get interface hash appended, Areas keep original names).
  - **Collision handling**: Appends numeric suffixes (`_2`, `_3`, etc.) if target folder names already exist in content root.
  - **Skip option**: Users can acknowledge the risk and skip migration, though this may cause symlink creation failures later.
- `MigrationCandidate` model — Represents a content folder found in system directories that needs migration. Contains path, content type (Object/Extensions/Areas), system type (KSim/Nemo), display name, and target path.
- `ContentMigrationService` — New service for migrating content folders from system directories to content root.
  - `DetermineMigrationTarget()` — Determines target paths with proper naming: extracts MIV from `*.VersionInfo.json` for Objects, generates hash from extension DLL versions for Extensions, uses original name for Areas.
  - `MigrateFolderAsync()` — Moves a single folder with error handling for permissions, I/O errors, and disk space issues.
  - `MigrateAllFoldersAsync()` — Batch migration with success/failure tracking and detailed result messages.
- `SymlinkService.DetectNonSymlinkFoldersAsync()` — Scans both KSim and Nemo system directories for Object, Extensions, and Area folders that are not symlinks. Returns list of `MigrationCandidate` objects.
- `ContentHelpers.GenerateExtensionHash()` — Static utility method for generating 10-character SHA256 hash from extension interface versions. Extracted from `DownloadContentWindowViewModel` for reuse across the application.

### Changed

- **Onboarding wizard now has 4 steps** (previously 3): Step 1 (K-Sim Connect CLI) → Step 2 (Content Root Folder) → **Step 3 (System Folder Check)** → Step 4 (Docker Runtime). Step indicator updated to show 4 circles.
- `SpiritService` changed from `internal` to `public` to allow instantiation in onboarding workflow.
- `DownloadContentWindowViewModel.GenerateExtensionHash()` removed — now calls `ContentHelpers.GenerateExtensionHash()` instead to eliminate code duplication.

### Technical Details

- **MIV extraction**: Reuses JSON parsing pattern from `ContentValidationService.IsObjectSubdirectoryCompatible()` to read first MIV from `*.VersionInfo.json` files in Object folders.
- **Extension hash generation**: Calls `SpiritService.GetExtensionInterfaceVersions()` to read DLL versions from migrated folder, then `ContentHelpers.GenerateExtensionHash()` to compute hash. No code duplication.
- **Folder naming examples**:
  - Object folder: `MyObjects` → `MyObjects_DCA51D089E` (MIV appended)
  - Extensions folder: `Extensions` → `Extensions_a1b2c3d4e5` (hash appended)
  - Area folder: `MyAreas` → `MyAreas` (no modification)

## 1.7.0

Released: 2026-03-06

### Added

- **3-step onboarding wizard** — Replaced the single-step content-root overlay with a full `OnboardingWindow` + `OnboardingWindowViewModel`. The wizard is shown at startup for new users and whenever the kc CLI is missing or onboarding has not been marked complete.
  - **Step 1 — K-Sim Connect CLI**: Runs `kc info` to detect installation and displays the installed product version. Runs `kc spirit simulator download -if` to probe login status. Provides a **Login** button that launches `kc login` in a browser. Provides an **Update** button that runs `kc update`, tracks the spawned installer process, and shows live status, then re-reads the version on completion.
  - **Step 2 — Content Root Folder**: Folder picker for the content root; subfolders (Objects, Extensions, Areas) are created automatically on advance.
  - **Step 3 — Docker Runtime**: Auto-detects installed Docker Desktop and Rancher Desktop runtimes; pre-selects whichever is currently running (defaults to Rancher if neither is running). Explains that a Docker runtime is required for RabbitMQ. Provides a **Download Rancher Desktop** button (uses existing `kc spirit tool download -pc ocean_prerequisites` flow). **Finish** always enabled so users can skip runtime installation.
- `KSimCliService.GetKcVersionAsync()` — runs `kc info` and parses the `Product version` line.
- `KSimCliService.CheckLoginAsync()` — probes `kc spirit simulator download -if` output for "not authenticated".
- `KSimCliService.RunLoginAsync()` — launches `kc login` via `Process.Start` with `UseShellExecute = true` so the browser opens.
- `KSimCliService.UpdateKcAsync()` — runs `kc update`, streams stdout to a status callback, then finds and waits for the spawned installer process before returning.
- `LaunchSettings.IsOnboardingComplete` — new boolean flag (`false` by default) that persists onboarding completion to `settings.json`.

### Changed

- **Onboarding is now a dedicated window** (`OnboardingWindow` / `OnboardingWindowViewModel`) instead of an inline overlay in `MainWindow`. `MainWindowViewModel` no longer contains any wizard state or commands.
- **App startup** (`App.axaml.cs`) decides at boot whether to show `OnboardingWindow` or go directly to `MainWindow`. Onboarding triggers when `IsOnboardingComplete = false`, `ContentRootFolder` is empty, or `kc.exe` is not in PATH. After the wizard completes, `MainWindow` is created and versions are loaded as normal.
- `DockerService.IsDockerRuntimeRunning(DockerRuntime)` changed from `private` to `public` so it can be used from `OnboardingWindowViewModel`.

### Removed

- `IsSetupRequired` and `PendingContentRootFolder` observable properties from `MainWindowViewModel`.
- `BrowseContentRootCommand` and `CompleteSetupCommand` relay commands from `MainWindowViewModel`.
- Setup wizard overlay `<Border>` from `MainWindow.axaml`.

## 1.6.0

Released: 2026-03-05

### Added

- **Single content root folder** — Replaced the three separate Objects/Extensions/Areas root folder settings with a single `ContentRootFolder`. The Objects, Extensions, and Areas subfolders are derived automatically.
- **First-run setup wizard** — When no content root folder is configured, the main window shows a full-screen setup panel requiring the user to select a content root before the application loads versions. The three subfolders are created automatically if they don't exist.
- **Auto-migration** — On startup, existing three-path settings are automatically migrated to `ContentRootFolder` when all three paths share the same parent directory and are named Objects/Extensions/Areas. If migration cannot be determined unambiguously, the setup wizard is shown instead.
- **Startup subfolder validation** — On each launch, ensures Objects/Extensions/Areas subfolders exist under the configured root; warns the user if creation fails.

### Changed

- **Content management and symlink activation are now always enabled** — The `EnableContentManagement` and `EnableSymlinkActivation` opt-in toggles have been removed. All users benefit from content management and automatic symlink activation when launching Resource Manager.
- Settings dialog now shows a single "Content Root Folder" field with a Browse button, replacing the three-folder pickers and two toggle checkboxes.
- The gear icon on version entries always opens the Content Management window (the fallback Version Settings read-only dialog has been removed).

### Removed

- `VersionSettingsWindow` and `VersionSettingsWindowViewModel` — the read-only version info dialog shown when content management was disabled.
- `EnableContentManagement` and `EnableSymlinkActivation` settings fields (kept as `[Obsolete]` in the model for one-time JSON migration only).
- `ObjectsRootFolder`, `ExtensionsRootFolder`, `AreasRootFolder` settings fields (kept as `[Obsolete]` for one-time migration only).

## 1.5.1

Released: 2026-02-28

### Added

- **Installation Settings** section in the Settings dialog
  - "Add desktop icons" checkbox (default: off) — passes `InstallDesktopShortcuts=1/0` to the Spirit installer when triggering installation
