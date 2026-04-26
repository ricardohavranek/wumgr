# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

WuMgr (Update Manager for Windows) is a C# Windows Forms desktop application (.NET Framework 4.6.1) that wraps the Windows Update Agent COM API to give users fine-grained control over Windows Update operations (search, download, install, hide, uninstall updates).

## Build

This is a Visual Studio solution targeting Windows. No cross-platform build is supported.

```bash
msbuild wumgr.sln /p:Configuration=Release
# or
msbuild wumgr.sln /p:Configuration=Debug
```

Output lands in `wumgr/bin/Release/` or `wumgr/bin/Debug/`.

There are no automated tests or linter configurations in this repository.

## Runtime Invocation

```
wumgr.exe -?              # help
wumgr.exe -tray           # start minimized to system tray
wumgr.exe -update         # auto-search for updates on startup
wumgr.exe -console        # show debug console window
wumgr.exe -onclose "cmd"  # run command before exit
```

## Architecture

The app follows a UI → Agent → COM API layered design:

- **`Program.cs`** — Entry point. Handles command-line parsing, single-instance enforcement via named pipe (`wumgr_pipe`), UAC elevation (via Task Scheduler bypass rather than manifest elevation), auto-start registry entries, and INI file path resolution.

- **`WuAgent.cs`** — Singleton core. Wraps the `WUApiLib` COM objects (`UpdateSession`, `UpdateSearcher`, `UpdateDownloader`, `UpdateInstaller`). Owns the canonical update lists: `mPendingUpdates`, `mInstalledUpdates`, `mHiddenUpdates`, `mUpdateHistory`. Supports both online (Windows Update servers) and offline (local CAB file) update sources.

- **`WuMgr.cs`** — Main Windows Form (~60K lines). All UI event handlers live here. Drives `WuAgent` and reflects its state in a `ListViewExtended`. Also owns the tray icon and settings dialogs.

- **`MsUpdate.cs`** — Data model. Wraps `IUpdate` and `IUpdateHistoryEntry2` COM objects into a managed class with properties for title, KB number, category, size, date, and state (Pending/Installed/Hidden/History).

- **`UpdateDownloader.cs`** / **`UpdateInstaller.cs`** — Async wrappers for download and installation phases. Use callbacks for progress and completion; `UpdateInstaller` handles reboot prompting.

- **`GPO.cs`** — Reads and writes Windows Group Policy registry keys to control Auto-Update behavior and optionally block Microsoft update servers (network GPO).

- **`Common/`** — Shared utilities: `AppLog.cs` (logging), `HttpTask.cs` (HTTP downloads), `PipeIPC.cs` (named-pipe IPC for single-instance), `MiscFunc.cs` (admin check helpers), `ListViewExtended.cs` (custom sortable/filterable ListView), `ServiceHelper.cs` (Windows service start/stop), `TokenManipulator.cs` (token privilege adjustments).

## Configuration (wumgr.ini)

Stored in the app directory or `%USERPROFILE%\Downloads\WuMgr\`. Read/written via P/Invoke (`GetPrivateProfileString` / `WritePrivateProfileString`). Key sections:

```ini
[Options]
Lang=          # UI language
LoadLists=0    # pre-load update lists at startup

[OnStart]
EnableWuAuServ=0
Exec=          # shell command to run on startup

[OnClose]
DisableWuAuServ=0
Exec=          # shell command to run before exit

[KB<number>]   # per-KB overrides
BlackList=1    # hide this KB
Remove=0       # uninstall this KB
Color=#ffffff  # highlight color in list
Select=1       # pre-select in UI
```

## Key COM Dependencies

- **`WUApiLib`** — Windows Update Agent API v2.0 (available on Windows Vista+)
- **`TaskScheduler`** — used for UAC bypass: the app schedules itself as a high-privilege task instead of using a manifest `requireAdministrator` level

## Notable Patterns

- **UAC bypass**: `SkipUacRun()` in `Program.cs` registers a Task Scheduler task running as SYSTEM to re-launch the process with elevated rights without a UAC prompt.
- **All files share the `wumgr` namespace** — there is no sub-namespace organization.
- **`WuMgr.Designer.cs`** is auto-generated; do not edit it manually.
- **`UpdateErrors.cs`** is a large static lookup table of Windows Update HRESULT codes — modify only to add/correct error entries.
