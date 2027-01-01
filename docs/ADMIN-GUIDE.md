# Snipwell administrator guide

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

This guide is for IT administrators who deploy Snipwell on managed Windows PCs and want to control how AI assistants can use it. It describes Snipwell 1.3.19 (the current release). Items marked **New in 1.3** arrived in that release.

**Short version.** Snipwell is offline and collects no data. Its AI assistant connector is off by default. You decide whether to allow it at all, which tools it may offer, and which sensitive actions are permitted, with registry values that you can deploy with Group Policy or Intune. A policy value always wins over the user's own setting.

- [1. Plan](#1-plan)
- [2. Installing: installer or MSIX](#2-installing-installer-or-msix)
- [3. Registry policies](#3-registry-policies)
- [4. The ADMX and ADML template](#4-the-admx-and-adml-template)
- [5. Deploying policy with Group Policy or Intune](#5-deploying-policy-with-group-policy-or-intune)
- [6. Turning tools off, one by one](#6-turning-tools-off-one-by-one)
- [7. Collecting the audit log](#7-collecting-the-audit-log)
- [8. Verifying a PC](#8-verifying-a-pc)
- [9. Where Snipwell keeps its files](#9-where-snipwell-keeps-its-files)
- [10. Connecting assistants on managed PCs](#10-connecting-assistants-on-managed-pcs)
- [11. Updating and removing](#11-updating-and-removing)
- [12. What Snipwell does not need](#12-what-snipwell-does-not-need)

## 1. Plan

Answer these before you roll out.

| Question | If yes | If no |
| --- | --- | --- |
| Are AI assistants allowed on these PCs at all? | Go on to the next question | Set `DisableAiAssistants` = 1. Snipwell works as a normal screenshot app and the connector refuses everything |
| Should assistants be able to edit and organise captures, or only capture and read? | Leave `AllowCreate` unset (on by default) | Set `AllowCreate` = 0 |
| Should assistants be able to replace the clipboard? | Set `AllowClipboardWrite` = 1 (users still get a prompt every time) | Set it to 0 |
| Should assistants be able to recycle files? | Set `AllowDeleteOwnCaptures` and/or `AllowModifyUserCaptures` | Set them to 0 |
| Do you want only certain tools? | Use `AllowedTools` | Leave it unset |

```mermaid
flowchart TD
    Q1{"Allow AI assistants<br/>on these PCs?"} -->|"no"| L0["Level 0: DisableAiAssistants = 1"]
    Q1 -->|"yes"| Q2{"Allow editing and<br/>organising captures?"}
    Q2 -->|"no"| L1["Level 1: observe only<br/>AllowCreate = 0"]
    Q2 -->|"yes"| Q3{"Allow clipboard or<br/>recycling?"}
    Q3 -->|"no"| L2["Level 2: observe and create<br/>clipboard, recycle = 0"]
    Q3 -->|"yes"| L3["Level 3: all tools<br/>(each still prompts)"]
    class Q1,Q2,Q3 core
    class L0 bad
    class L1,L2 safe
    class L3 warn
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

The levels are only a way to think about it. Each value is independent, and `AllowedTools` / `DisabledTools` can narrow things further.

## 2. Installing: installer or MSIX

Snipwell comes in two forms. Both contain the same program files, including `snipwell-mcp.exe`.

| | Installer | MSIX package |
| --- | --- | --- |
| File | `Snipwell-Setup-1.3.19.exe` (built with Inno Setup) | `Snipwell.msix` (and `Snipwell.msixupload` for the Store) |
| Installs for | The current user only (the installer asks for no administrator rights) | The user who installs it, from the Store or with `Add-AppxPackage` |
| Default location | `%LOCALAPPDATA%\Programs\Snipwell` | The Windows package store |
| Minimum Windows | Windows 10 version 1809 (build 17763) | Windows 10 version 2004 (build 19041) |
| How assistants start the connector | By full path: `%LOCALAPPDATA%\Programs\Snipwell\snipwell-mcp.exe` | By the command-line alias `snipwell-mcp.exe` (on the PATH) |
| Signing | Not code-signed at the time of writing | Signed by the Store when published there. For your own distribution, you sign it with a certificate your PCs trust |
| Upgrades | Run the new installer; it upgrades in place and keeps "Start with Windows" | Install the new package version |

```mermaid
flowchart TD
    S["Choose how to deploy"] --> Q1{"Do your PCs block<br/>unsigned programs?"}
    Q1 -->|"yes"| M["Use the MSIX package.<br/>No security setting<br/>needs to change"]
    Q1 -->|"no"| Q2{"Do you manage apps<br/>through the Store<br/>or MSIX tooling?"}
    Q2 -->|"yes"| M
    Q2 -->|"no"| I["Use the installer"]
    M --> P["Then deploy the policy values"]
    I --> P
    class S,Q1,Q2 core
    class M,I safe
    class P warn
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

### Installer

The installer is an Inno Setup program. Inno Setup provides its own standard command-line switches, and Snipwell's setup script does not change them. Its script marks the "Launch Snipwell" step to be skipped in silent mode, so silent installs are expected to work. Test these on a pilot PC first:

```text
Snipwell-Setup-1.3.19.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
Snipwell-Setup-1.3.19.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /DIR="C:\Users\<user>\AppData\Local\Programs\Snipwell"
Snipwell-Setup-1.3.19.exe /SILENT /LOG="C:\Temp\snipwell-setup.log"
```

- It installs for the user who runs it. It does not ask for administrator rights.
- It closes a running Snipwell during an upgrade and removes leftovers of the old name (Krishna Capture).
- It can create a desktop shortcut (an optional task, off by default).
- Uninstall from **Settings > Apps**. The uninstaller also removes the folder of connection status files; it does not touch captures, settings or logs.

### MSIX

The package contains two applications: **Snipwell** (the visible app) and **SnipwellMcp** (the hidden connector entry that provides the `snipwell-mcp.exe` alias). Package identity is name `KrishnaCapture` and publisher `CN=Krishna Venkataraman`; the version is `1.3.0.0`.

- From the Store, Windows handles signing and updates.
- To distribute the file yourself, the package must be signed with a certificate that your PCs trust. Snipwell does not ship a signing certificate and you should never put one in a repository.
- Example for a test install: `Add-AppxPackage .\Snipwell.msix`. Remove it with `Get-AppxPackage <package name> | Remove-AppxPackage`. The manifest in the repository uses the name `KrishnaCapture`; a package published through the Store uses the name the Store assigns, so look it up with `Get-AppxPackage *Snipwell*` or `Get-AppxPackage *Krishna*`.
- Packaged apps get their own view of some AppData paths. The app and the connector are in the same package, so they see the same settings and log files. Programs outside the package (such as an assistant) see the real AppData folders.

### If a security rule blocks the connector

On PCs with strict attack surface reduction (ASR) rules, an unsigned, unpackaged `snipwell-mcp.exe` can be blocked (this was seen in testing, with the rule id C1DB55AB in the event). The recommended fix is to deploy the **MSIX** package, whose connector is packaged and runs through the alias. Snipwell never asks you to change Defender or ASR settings, add exclusions or work around your controls.

## 3. Registry policies

All policy values are read from the registry every time an assistant makes a request, so changes apply immediately, with no restart of Snipwell.

### Which keys are read

The connector reads **every** AI assistant policy value from **both** of these keys, in both hives:

| Order | Hive | Key |
| --- | --- | --- |
| 1 (wins) | `HKEY_LOCAL_MACHINE` | `SOFTWARE\Policies\Snipwell` |
| 2 | `HKEY_LOCAL_MACHINE` | `SOFTWARE\Policies\Flick` |
| 3 | `HKEY_CURRENT_USER` | `SOFTWARE\Policies\Snipwell` |
| 4 (last) | `HKEY_CURRENT_USER` | `SOFTWARE\Policies\Flick` |

(`Flick` is Snipwell's older internal name. Both names are supported on purpose, so earlier policies keep working.)

- For each value, the **first location where it exists** is used. A machine value therefore beats a user value, and within a hive the `Snipwell` key beats the `Flick` key.
- `DisableAiAssistants` is the exception: if it equals **1** in **any** of the four places, the connector is off. A value of 0 does not undo a 1 elsewhere.
- A value that does not exist leaves the person's own switch in charge.

### Which key the ADMX template writes

The shipped template writes some values under `Policies\Flick` and the 1.3 values under `Policies\Snipwell`. Because the connector reads both, this does not matter for the connector, but it matters if you check the registry by hand:

| Value | Type | Written by the template under | Meaning |
| --- | --- | --- | --- |
| `DisableAiAssistants` | DWORD | `Policies\Flick` | 1 = the whole connector is off |
| `AllowCreate` **(new in 1.3)** | DWORD | `Policies\Snipwell` | 1 or 0: force "make new files from captures" on or off |
| `AllowOpenInApp` **(new)** | DWORD | `Policies\Snipwell` | 1 or 0: force "open captures in Snipwell" on or off |
| `AllowClipboardWrite` **(new)** | DWORD | `Policies\Snipwell` | 1 or 0: force the clipboard switch (it still asks every time) |
| `AllowDeleteOwnCaptures` **(new)** | DWORD | `Policies\Snipwell` | 1 or 0: force "recycle captures the assistant made" |
| `AllowModifyUserCaptures` **(new)** | DWORD | `Policies\Snipwell` | 1 or 0: force "rename, tag or recycle the user's own captures" |
| `AllowedTools` **(new)** | String (REG_SZ) | `Policies\Snipwell` | Only these tools work (see section 6) |
| `DisabledTools` **(new)** | String (REG_SZ) | `Policies\Snipwell` | These tools do not work |

For the `Allow...` DWORDs, any non-zero value counts as on and 0 as off. If you deploy by registry yourself, you may write all of them under `Policies\Snipwell` (or all under `Policies\Flick`); the connector accepts either.

```mermaid
flowchart LR
    A["Policy value needed"] --> B["HKLM Policies\Snipwell"]
    B -->|"not set"| C["HKLM Policies\Flick"]
    C -->|"not set"| D["HKCU Policies\Snipwell"]
    D -->|"not set"| E["HKCU Policies\Flick"]
    E -->|"not set"| F["The person's own switch"]
    B -->|"set"| G["Use it"]
    C -->|"set"| G
    D -->|"set"| G
    E -->|"set"| G
    class A,B,C,D,E core
    class F warn
    class G safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

### Other Snipwell policies (not part of the connector)

The app itself also reads these values from `HKLM\SOFTWARE\Policies\Flick` and `HKCU\SOFTWARE\Policies\Flick` only (machine first): `DisableRecording`, `DisableStartWithWindows`, `ForceAuditLog`, `DisableHistory`, `DisableNetwork` (all DWORD 1), `MaxHistoryRetentionDays` (DWORD) and `ForceSaveFolder` (string; the machine value wins). They control the app, not the connector. `ForceAuditLog` concerns the app's own optional audit log; the connector's activity log is always on and is not controlled by it.

### Example registry file

```text
Windows Registry Editor Version 5.00

; Allow assistants, but no clipboard, no recycling, and only these tools.
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Snipwell]
"AllowClipboardWrite"=dword:00000000
"AllowDeleteOwnCaptures"=dword:00000000
"AllowModifyUserCaptures"=dword:00000000
"AllowedTools"="list_windows,capture_window,capture_region,read_text,get_capture,search_captures,edit_capture,export"
```

To switch the whole connector off:

```text
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Snipwell]
"DisableAiAssistants"=dword:00000001
```

## 4. The ADMX and ADML template

Snipwell ships an administrative template so you can set the policies in the Group Policy editor:

| File | Purpose | Copy to |
| --- | --- | --- |
| `Flick.admx` | The policy definitions | `%SystemRoot%\PolicyDefinitions\` |
| `Flick.adml` | The English text and help | `%SystemRoot%\PolicyDefinitions\en-US\` |

(On a domain with a central store, copy both files to the matching folders of your central policy definitions share instead.) The files are in the repository under `packaging/admx/`.

After copying them, the policies appear under **Windows Components > Snipwell**, in the categories **Privacy and data** and **Features**. Each policy is available as a computer policy and a user policy. The AI assistant policies are in **Features**:

| Policy name in the editor | Value it sets |
| --- | --- |
| Disable AI assistant access | `DisableAiAssistants` |
| Allow AI assistants to create files | `AllowCreate` |
| Allow AI assistants to open captures in Snipwell | `AllowOpenInApp` |
| Allow AI assistants to write to the clipboard | `AllowClipboardWrite` |
| Allow AI assistants to recycle captures they made | `AllowDeleteOwnCaptures` |
| Allow AI assistants to change the user's captures | `AllowModifyUserCaptures` |
| Only allow these AI assistant tools | `AllowedTools` |
| Turn off these AI assistant tools | `DisabledTools` |

For the `Allow...` policies: **Enabled** writes 1, **Disabled** writes 0 (never allowed, and the user cannot turn it on), and **Not configured** leaves the choice to the user. For the two tool lists, enable the policy and type the tool names separated by commas.

## 5. Deploying policy with Group Policy or Intune

```mermaid
flowchart LR
    A["Pick the values<br/>(section 1)"] --> B{"How do you<br/>manage PCs?"}
    B -->|"Group Policy"| C["Install the ADMX and ADML,<br/>then edit a GPO"]
    B -->|"Intune or another tool"| D["Deploy the registry values<br/>with a script, or import<br/>the ADMX"]
    C --> E["Link the GPO to the PCs"]
    D --> F["Assign to the devices"]
    E --> G["Check with<br/>get_capabilities"]
    F --> G
    class A,B core
    class C,D,E,F warn
    class G safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

### Group Policy

1. Install the ADMX and ADML files (section 4).
2. In the Group Policy Management Editor open **Computer Configuration > Administrative Templates > Windows Components > Snipwell > Features**.
3. Set the policies you decided on. For example, to block assistants: enable **Disable AI assistant access**.
4. Link the GPO to the OUs with the PCs, and run `gpupdate /force` on a pilot PC.

You can also use **Group Policy Preferences > Registry** to write the values from section 3 without the template.

### Intune and other management tools

Choose one of these:

- **Registry through a script.** Run a PowerShell script as the system account (Intune platform scripts, or the equivalent in your tool):

```powershell
# Allow assistants, no clipboard, no recycling, tools limited to a short list.
$key = 'HKLM:\SOFTWARE\Policies\Snipwell'
New-Item -Path $key -Force | Out-Null
Set-ItemProperty -Path $key -Name 'AllowClipboardWrite'       -Type DWord  -Value 0
Set-ItemProperty -Path $key -Name 'AllowDeleteOwnCaptures'    -Type DWord  -Value 0
Set-ItemProperty -Path $key -Name 'AllowModifyUserCaptures'   -Type DWord  -Value 0
Set-ItemProperty -Path $key -Name 'AllowedTools'              -Type String -Value 'list_windows,capture_window,read_text,get_capture,edit_capture,export'
```

```powershell
# Turn the whole AI assistant connector off.
$key = 'HKLM:\SOFTWARE\Policies\Snipwell'
New-Item -Path $key -Force | Out-Null
Set-ItemProperty -Path $key -Name 'DisableAiAssistants' -Type DWord -Value 1
```

- **Import the ADMX.** Intune can import custom ADMX files, after which the Snipwell policies can be set like any other administrative template setting.
- **Remove a policy** by deleting the value (for example `Remove-ItemProperty -Path $key -Name AllowedTools`). A missing value means "the person decides".

Because the connector re-reads the registry for every request, a changed value applies on the assistant's next call. Assistants that cached the tool list will see the change when Snipwell sends its tool-list-changed notice, or after the assistant is restarted.

## 6. Turning tools off, one by one

There are 19 tools. Names are case-insensitive. In `AllowedTools` and `DisabledTools` you can separate names with commas, semicolons, spaces or new lines.

| Tool | Group |
| --- | --- |
| `get_capabilities` | Always available (cannot be turned off) |
| `list_displays`, `list_windows`, `capture_screen`, `capture_window`, `capture_region`, `read_text`, `sample_colors`, `compare_captures` | Observe (the master switch only) |
| `list_recent_captures`, `get_capture`, `search_captures`, `edit_capture`, `annotate_capture`, `export`, `update_capture` | Create (`AllowCreate`) |
| `open_in_snipwell` | `AllowOpenInApp` |
| `delete_capture` | `AllowDeleteOwnCaptures` or `AllowModifyUserCaptures` |
| `copy_to_clipboard` | `AllowClipboardWrite` |

Two ways to narrow it:

- **Block a few:** `DisabledTools` = `capture_screen,copy_to_clipboard,delete_capture`. Everything else stays as it is.
- **Allow only a few:** `AllowedTools` = `list_windows,capture_window,read_text`. Everything else is off, except `get_capabilities`, which is always available. **An empty `AllowedTools` value blocks every tool except `get_capabilities`.**

A blocked tool is removed from the tool list the assistant sees, and any call to it returns `TOOL_DISABLED` (`details.reason: "policy"`). The check order is in [SECURITY.md](SECURITY.md#8-switches-and-administrator-lockdown).

Common recipes:

| Goal | Values |
| --- | --- |
| No assistants at all | `DisableAiAssistants` = 1 |
| Read-only screens, no files made by edits | `AllowCreate` = 0, `AllowOpenInApp` = 0, `AllowClipboardWrite` = 0, `AllowDeleteOwnCaptures` = 0, `AllowModifyUserCaptures` = 0 |
| No full-screen captures | `DisabledTools` = `capture_screen` |
| No way to reach the clipboard or the Recycle Bin | `AllowClipboardWrite` = 0, `AllowDeleteOwnCaptures` = 0, `AllowModifyUserCaptures` = 0 |
| Window captures and OCR only | `AllowedTools` = `list_windows,capture_window,read_text` |

Note: capture tools save the capture to the Library by default (a setting the user controls in Settings, or an assistant can choose per call). `AllowCreate` concerns the Create group tools (editing, exporting, searching, listing, updating), not saving the capture itself.

## 7. Collecting the audit log

Every request, refusal and replay is appended to a JSON-lines file on the PC:

- **File:** `%LOCALAPPDATA%\Snipwell\mcp-audit.log` for each user (for the Store package this is the packaged view of that path).
- **Rotation:** at 5 MB the file is renamed to `mcp-audit.log.1` and a new one starts, so keep your collection interval short enough not to miss a rotation, and collect both files.
- **Format:** one JSON object per line with `ts`, `client`, `tool`, `outcome`, `detail` and (1.3) `conn`, `client_version`, `code`, `consent`, `replayed`, `duration_ms`, `bytes`. Field details and a sample are in [SECURITY.md](SECURITY.md#7-the-audit-log).
- **Content:** no images, no recognised text and no clipboard text. It can include window titles of denied captures and capture file names.
- **Always on.** The connector's log is not controlled by a policy; `ForceAuditLog` is a different setting for the app.

```mermaid
flowchart LR
    A["snipwell-mcp.exe<br/>writes mcp-audit.log"] --> B["File forwarder or<br/>scheduled collection"]
    B --> C["Your log store"]
    C --> D["Queries and alerts"]
    class A core
    class B warn
    class C,D safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

Any tool that can read a text file with one JSON object per line can collect it (a log forwarder agent, a scheduled task that copies the file, a management-tool script). Because the log is a plain file that a program running as the user could change, forward it off the PC if you need a record you can rely on.

Example PowerShell to summarise one PC's log (denied and blocked requests today):

```powershell
$log = Join-Path $env:LOCALAPPDATA 'Snipwell\mcp-audit.log'
Get-Content $log |
  ForEach-Object { $_ | ConvertFrom-Json } |
  Where-Object { $_.outcome -in 'denied','blocked_by_policy','rate_limited','refused' } |
  Select-Object ts, client, tool, outcome, code, detail |
  Format-Table -AutoSize
```

Outcomes you will see: `ok`, `denied`, `refused`, `rate_limited`, `access_off`, `blocked_by_policy`, `tool_disabled`, `replayed`, `error`.

## 8. Verifying a PC

1. **Check the registry.** `reg query HKLM\SOFTWARE\Policies\Snipwell` and `reg query HKLM\SOFTWARE\Policies\Flick` show what the PC has.
2. **Ask Snipwell itself.** An MCP client can call `get_capabilities`. It reports `access` (`on`, `off` or `off_by_policy`), `policy_source` (which key the values came from: `Snipwell`, `Flick`, `policy` or `none`) and the status of every tool (`enabled`, `access_off`, `disabled_by_user` or `disabled_by_policy`). It works even when access is off and never prompts.
3. **Look at the log.** A blocked request shows `blocked_by_policy` or `tool_disabled` and the code.

```mermaid
flowchart TD
    A["Policy applied?"] --> B["Check the registry<br/>for the values"]
    B --> C["Call get_capabilities<br/>from an MCP client"]
    C --> D{"access and tools<br/>as expected?"}
    D -->|"yes"| E["Done"]
    D -->|"no"| F["Check key and hive order,<br/>a value of 0 vs 1,<br/>and that policy has refreshed"]
    F --> B
    class A,B,C,D core
    class E safe
    class F warn
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

## 9. Where Snipwell keeps its files

Per user. Nothing is stored machine-wide except what you deploy.

| Path | Contents |
| --- | --- |
| `%APPDATA%\Snipwell\mcp.json` | The person's AI assistant switches and limits |
| `%LOCALAPPDATA%\Snipwell\mcp-audit.log` (and `.log.1`) | Activity log |
| `%LOCALAPPDATA%\Snipwell\mcp-sessions\` | One small status file per connected assistant |
| `%LOCALAPPDATA%\Snipwell\mcp-idempotency.json` | **New in 1.3.** Results kept for up to an hour for assistants that use retry keys. May include a returned image and OCR text |
| `%LOCALAPPDATA%\Snipwell\mcp-open-request.json` | **New in 1.3.** Short-lived request to show a capture |
| `%USERPROFILE%\Pictures\Snipwell\` (default) | Captures, exports, and `.kcap.json` sidecars |

Snipwell has no machine-wide data store and no service.

**Clipboard.** Every image, text and colour copy from Snipwell is marked with Windows clipboard flags (`CanUploadToCloudClipboard` = 0) so Windows won't sync it to your other devices. **Settings > Keep captures in clipboard history** is on by default, so you can paste earlier copies with **Win+V** on this PC. Turn it off to exclude new copies from clipboard history as well, using `CanIncludeInClipboardHistory` = 0 and `ExcludeClipboardContentFromMonitorProcessing`.

## 10. Connecting assistants on managed PCs

Snipwell does not push anything into an assistant. Each user connects their own assistant:

- In the app: **Settings > AI assistants > Connect** for Claude Desktop, Cursor or VS Code. It edits only the `snipwell` entry of that assistant's config file and keeps a `.bak` copy.
- By command line: `snipwell-mcp.exe --status` shows which assistants are set up, `--connect <claude|cursor|vscode>` and `--disconnect <claude|cursor|vscode>` change one, and `--print-config` prints a snippet for any other MCP client. Add `--command <path>` to set the command written into the config.
- Connecting never turns on the master switch. The user (or policy) still decides that.

If you manage assistants' own config files, the entry looks like this (installer: use the full path; MSIX: use the alias):

```json
{ "mcpServers": { "snipwell": { "command": "snipwell-mcp.exe" } } }
```

With the Store package, Windows redirects files a packaged app creates under AppData, so Snipwell refuses to create a new assistant config file from the packaged app. The assistant must have been opened once so its config exists, or the user can use **Copy config**.

## 11. Updating and removing

- **Updating:** install the new version over the old one. Existing AI assistant settings are kept. New 1.3 switches start at their defaults (make new files and open in Snipwell on; clipboard, recycling and changing the user's captures off). Assistants that cached the tool list should be restarted to see new tools.
- **New policy values** appear when you update the ADMX and ADML files. Copy the new template files before you set the new policies.
- **Removing (installer):** uninstall from Settings > Apps. Captures, settings and logs are left; remove `%APPDATA%\Snipwell` and `%LOCALAPPDATA%\Snipwell` if you want them gone. Remove the registry policy values you deployed.
- **Removing (MSIX):** `Get-AppxPackage <package name> | Remove-AppxPackage` (see section 2 for the package name).
- **Assistant config entries** are not removed by uninstalling. Use **Disconnect** (or `snipwell-mcp.exe --disconnect <client>`) before you uninstall.

## 12. What Snipwell does not need

- **No network access.** Snipwell opens no inbound or outbound connections for its features, so no firewall rule is required. (The About page has a LinkedIn link that opens in the user's browser only when clicked.)
- **No administrator rights** to install the installer build or to run.
- **No service or driver.** "Start with Windows" is an optional per-user start-up entry that the user can turn off, and `DisableStartWithWindows` can block.
- **No account, licence server or update channel.**
- **No change to antivirus or ASR settings.** If a rule blocks the unpackaged connector, use the MSIX package.

See also: [SECURITY.md](SECURITY.md) for the threat model and safeguards, [TROUBLESHOOTING.md](TROUBLESHOOTING.md), and [TOOLS-REFERENCE.md](TOOLS-REFERENCE.md).
