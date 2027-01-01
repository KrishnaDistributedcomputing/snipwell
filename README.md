# Snipwell: Screenshot & Screen Recorder

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

**The screenshot tool your AI assistant can safely use.**

AI assistants like Claude, Cursor and VS Code can capture, read and annotate your screen through Snipwell's local MCP connector. You stay in control: a consent prompt before every capture, an activity log of every request, file access sandboxed to your captures folder, and an IT off switch through Group Policy. It's 100% local, with no telemetry.

Snipwell is also a complete screen capture and screen recording app for Windows 10/11, by Krishna Venkataraman: capture a region, a window or the full screen, mark it up in the built-in editor, and record the screen to MP4. (Snipwell was called Krishna Capture before version 1.1.0.) See [PRIVACY.md](PRIVACY.md).

## Quick facts

| Attribute | Details |
| --- | --- |
| What it is | A screenshot, annotation, text recognition (OCR) and screen recording app |
| Current published version | Snipwell 1.3.18 |
| Platform | Windows 10 and 11 (64-bit, x64) |
| Cost | Free; no account required |
| Privacy | Works offline with no telemetry; captures are saved locally, by default in `Pictures\Snipwell` |
| AI assistants | Optional local MCP connector over stdio; off by default, and you approve every capture |
| Downloads | Windows installer and portable zip on GitHub, plus the Store listing linked under Download & set up; the VS Code extension is a preview |

## Download & set up

| Get | Download |
| --- | --- |
| **Snipwell for Windows 10/11 (installer)** | [Snipwell-Setup-1.3.18.exe](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.18/Snipwell-Setup-1.3.18.exe) · [checksum](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.18/Snipwell-Setup-1.3.18.exe.sha256) |
| **Snipwell for Windows 10/11 (portable zip)** | [Snipwell-1.3.18-win-x64.zip](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.18/Snipwell-1.3.18-win-x64.zip) · [checksum](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.18/Snipwell-1.3.18-win-x64.zip.sha256) |
| **Snipwell for VS Code (preview)** | [snipwell-0.2.3.vsix](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.12/snipwell-0.2.3.vsix) |

The Windows installer and portable zip are on the [latest release](https://github.com/KrishnaDistributedcomputing/snipwell/releases/latest), and Snipwell is also in the [Microsoft Store](https://apps.microsoft.com/detail/9NCD0FTCD9GN). The VS Code extension 0.2.3 is attached to the [1.3.12 release](https://github.com/KrishnaDistributedcomputing/snipwell/releases/tag/v1.3.12). Microsoft Store updates roll out gradually; the GitHub release page always has the latest installer. The installer needs no administrator rights. It isn't code-signed yet, so Windows SmartScreen may warn you; check the SHA-256 in [Verify the download](#verify-the-download) first.

**Guides:** [Help guide for the VS Code extension](vscode/media/help/help.md) · [Extension README](vscode/README.md) · [New developer guide](docs/NEW-DEVELOPER-GUIDE.md) · [VS Code and Visual Studio security](docs/VSCODE-SECURITY.md) · [Security best practices](docs/SECURITY-BEST-PRACTICES.md) · [Publishing the VS Code extension](docs/PUBLISHING-VSCODE.md) · [Install the VS Code extension: picture guide](docs/INSTALL-VSCODE-EXTENSION.md) · [User guide](docs/GUIDE.md)

### Install the VS Code extension (preview)

**Picture guide, step by step: [Install the VS Code extension](docs/INSTALL-VSCODE-EXTENSION.md).** It shows three ways to install: from the Extensions view (search for Snipwell and pick the one by **Apps By Krishna**), with the Quick Open command, or from the .vsix file.

1. Download [snipwell-0.2.3.vsix](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.12/snipwell-0.2.3.vsix).
2. In VS Code, open the **Extensions** view (Ctrl+Shift+X), click the **...** menu at the top of the view, and choose **Install from VSIX...**.
3. Pick the downloaded file. Reload VS Code if it asks.
4. Open **Snipwell** in the activity bar and follow the walkthrough. To let an assistant use Snipwell, also set up the connector as described in the [new developer guide](docs/NEW-DEVELOPER-GUIDE.md).

You can check the download first: `Get-FileHash .\snipwell-0.2.3.vsix -Algorithm SHA256` should give `7e219d3b5baa3ce9ee0b38f360867e198f0610ac1922347a637e4d4109604305`.


## Why Snipwell?

<a id="why-teams-choose-snipwell"></a>

Snipwell lets AI assistants see and understand your screen with your approval. An assistant can ask for a screenshot of a window, an area or a display, read its text with on-device OCR and mark it up, while you stay in control.

- **Made for AI assistants.** Works with Claude Desktop, Cursor, VS Code (Copilot) and Claude Code through the open Model Context Protocol (MCP).
- **Consent-first and auditable.** Assistant access is off until you turn it on, and every capture needs Allow once, Allow for this session, or Deny. Every assistant request is written to a local activity log you can read in Settings, and a tray icon shows when an assistant is connected.
- **Free, private and offline.** No account, no uploads and no telemetry. Snipwell makes no network connections, and captures stay in folders you control on your PC.
- **Locked down by design.** The connector talks over stdio only and opens no network port. Assistants can open image files only inside the Snipwell captures folder.
- **Manageable by IT.** A Group Policy value (`DisableAiAssistants`) turns assistant access off across managed PCs.
- **Everything in one app.** Capture, markup, scrolling capture, recording, OCR and a searchable library.
- **Verifiable downloads.** A SHA-256 checksum is published for every release, so you can check your download.

## Documentation

| Read this | When you want to |
| --- | --- |
| [User guide](docs/GUIDE.md) | Install Snipwell, take and edit captures, and set up an AI assistant |
| [Capture guide](docs/CAPTURE-GUIDE.md) | Follow step-by-step capture instructions, and learn where captures are stored and how files are organised |
| [Examples](docs/EXAMPLES.md) | See things to ask an assistant and sample tool calls |
| [Tools reference](docs/TOOLS-REFERENCE.md) | Look up every assistant tool, its parameters, results, errors and consent rules |
| [Security](docs/SECURITY.md) | Understand the threat model, consent prompts, sandbox, limits, audit log, and how to report a vulnerability |
| [Administrator guide](docs/ADMIN-GUIDE.md) | Deploy Snipwell, set Group Policy or Intune policy, turn tools off, and collect the audit log |
| [Architecture](docs/ARCHITECTURE.md) | See how the parts fit together, with diagrams |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | Fix connection, consent, capture and policy problems |
| [FAQ](docs/FAQ.md) | Get quick answers |
| [Feedback](docs/FEEDBACK.md) | Report a bug, ask for a feature or share what you think |
| [Building](docs/BUILDING.md) | Build, test and package Snipwell from source |
| [Changelog](CHANGELOG.md) | See what changed in each version |
| [Privacy](PRIVACY.md) | Read the privacy policy |
| [History](docs/HISTORY.md) | Read the project history |
| [New developer guide](docs/NEW-DEVELOPER-GUIDE.md) | Follow a step-by-step, explained path from installing Snipwell to connecting an AI assistant and writing specs with tagged screenshots in VS Code |
| [VS Code extension](vscode/README.md) | Use the Snipwell extension for VS Code: spec images with tags, references, the figure index and Copilot |
| [VS Code and Visual Studio security](docs/VSCODE-SECURITY.md) | Configure Workspace Trust, MCP server trust, tool approvals and MCP policies in VS Code and Visual Studio 2022 |
| [Security best practices](docs/SECURITY-BEST-PRACTICES.md) | Step-by-step hardening with ready-to-copy samples: settings, team policy, consent, redaction, untrusted screen text, audit log, installer checks, incident checklist, and checklists for individuals and IT |
| [Install the VS Code extension](docs/INSTALL-VSCODE-EXTENSION.md) | Follow a picture-by-picture guide to install the Snipwell extension in VS Code, check it works, and fix common problems |
| [Publishing the VS Code extension](docs/PUBLISHING-VSCODE.md) | Package and publish the VS Code extension to the Visual Studio Marketplace, update, unpublish or remove it |

## Feedback

Snipwell has no telemetry and sends nothing from your PC, so GitHub Issues is how you tell us what works and what does not.

- **Report a bug, suggest a feature or send general feedback:** [open a GitHub issue](https://github.com/KrishnaDistributedcomputing/snipwell/issues/new/choose) and choose the bug report, feature request or general feedback form. For bugs, include your Snipwell version, Windows build, the steps, the AI assistant you used, and any activity log lines with private details removed.
- **Please do not attach screenshots that contain personal information.**
- **VS Code extension questions and reviews:** the Q & A and Ratings & Review tabs of the [Marketplace page](https://marketplace.visualstudio.com/items?itemName=krishna-venkataraman.snipwell).
- **In the app:** **Help > Send feedback** opens the same GitHub issue chooser.
- Security problems: do not use a public issue. See [docs/SECURITY.md](docs/SECURITY.md).

Details are in [docs/FEEDBACK.md](docs/FEEDBACK.md).

## Release notes

The current published release is Snipwell 1.3.18. It keeps the original capture when you save a project, adds safer file handling and groups the Editor toolbar by colour. See the [changelog](CHANGELOG.md) for the full history.

<a id="whats-new-in-1318"></a>

## Download

**[Download Snipwell-Setup-1.3.18.exe](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.18/Snipwell-Setup-1.3.18.exe)** (Windows x64, 38 MB, 40,164,301 bytes). The [releases page](https://github.com/KrishnaDistributedcomputing/snipwell/releases) keeps the notes for earlier versions.

[Download Snipwell-1.3.18-win-x64.zip](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.18/Snipwell-1.3.18-win-x64.zip) (Windows x64, 52 MB, 54,840,017 bytes).

All releases: https://github.com/KrishnaDistributedcomputing/snipwell/releases

The installer needs no administrator rights. It installs per user to `%LOCALAPPDATA%\Programs\Snipwell`, adds a Start menu shortcut and an uninstaller, and includes the .NET and Windows App SDK runtimes, so nothing else needs to be installed.

## What it looks like

| | |
|---|---|
| ![Capture page](docs/images/snipwell-1.3.18-capture-page.png) | ![Editor](docs/images/snipwell-1.3.18-editor-wide.png) |
| **Capture page**: Image and Video, the capture tiles and the main Capture button. | **Editor**: tools grouped into Edit, Annotate, View and File. |
| ![Blur at 60%](docs/images/snipwell-1.3.18-blur-60.png) | ![Zoom and Delete region](docs/images/snipwell-1.3.18-zoom-delete.png) |
| **Blur**: the caution bar offers Use solid fill. Delete region is on the right. | **Zoom**: one zoom percentage between the zoom buttons. |
| ![Clipboard settings](docs/images/snipwell-1.3.18-clipboard-settings.png) | ![File location menu](docs/images/snipwell-1.3.18-file-location.png) |
| **Settings**: start in the Mini window and keep captures in clipboard history. | **Library**: right-click to find a file or copy its path. |

The screenshots above are from Snipwell 1.3.18 and use sample images. The AI assistant screenshots below are from earlier versions: the Connect screenshot is from Snipwell 1.2.0, and the other AI assistant screenshots are from Snipwell 1.1.0 (the Recent captures thumbnails are pixelated for privacy).

## What it does

- **Capture** a region, a window or the full screen. Optional delay, cursor, scrolling capture and "repeat last".
- **Edit** with arrows, lines, shapes, numbered steps, highlighter, pen, text, callouts, tags and crop, in a colour-grouped toolbar. Press **B** for **Blur**, choose a strength from 0% to 100%, and pick Smooth blur, Pixelate (mosaic) or Frosted. For private details, use **100%** for a solid fill.
- **Record** the screen as an H.264 MP4.
- **Copy Text (OCR)** from anywhere on screen, using Windows OCR on your PC.
- **Print** captures with their annotations (**Ctrl+P**), and **save projects** as separate `.kcap` files without changing the original capture.
- **Mini window**: a small, light, always-on-top panel for capturing without the main window. It hides while the screen is captured.
- **UI spec sheet**: turn a capture into a design spec with colours, contrast checks, text sizes and layout, saved as Markdown, design tokens (JSON), Figma tokens or an AI handoff prompt. Made on your PC.
- **Modern light look** for the main window and the mini window.
- **Library** of all your captures with search and tags.
- **File location**: right-click a capture or recording to open its folder or copy its path.
- **Clipboard privacy**: copies are marked so Windows won't sync them to other devices, and you can exclude them from clipboard history.
- **AI assistant connector**: assistants can capture, read and annotate your screen with your permission (see below).
- Optional offline **voice commands**, nine themes, and adjustable text size.

## Use with AI assistants

Snipwell is the screenshot tool your AI assistant can use. Claude Desktop, Cursor, VS Code (GitHub Copilot Chat in Agent mode) and Claude Code can ask Snipwell to capture your screen, a window or an area, read the text in it, and mark it up, so you can say things like *"screenshot the VS Code window and tell me why the build failed"* or *"capture the dashboard, box the number that dropped and blur the customer names"*.

**How it works:**

```mermaid
flowchart LR
    subgraph Agent["AI assistant (Claude Desktop, Cursor, VS Code)"]
        LLM[Assistant] --> Client[MCP client]
    end
    Client <-->|"stdio, local only, no network"| MCP
    subgraph PC["Your Windows PC"]
        MCP["snipwell-mcp.exe (headless)"]
        MCP --> Guard["Safety layer: off by default, IT policy check, rate limits"]
        Guard --> Consent{"Consent prompt: allow once, allow for session, or deny"}
        Consent -->|allowed| Core["Snipwell core: capture, OCR, annotate"]
        Core --> Screen[(Screens and windows)]
        Core --> Lib[(Captures folder, sandboxed)]
        MCP --> Audit[(Local activity log)]
        MCP --> Tray[Tray icon while connected]
        App["Snipwell app: Settings, AI assistants"] -.->|turns on and off| Guard
    end
```

**You stay in control:**

- **Off until you turn it on** in **Settings > AI assistants**.
- **Every capture asks you first.** A Snipwell prompt says which assistant wants what. Choose **Allow once**, **Allow for this session** (until the assistant disconnects), or **Deny**. Unanswered prompts are denied after 60 seconds.
- **You can see when an assistant is connected.** A Snipwell icon appears in the notification area. Right-click it to revoke session permissions, open the activity log, or disconnect the assistant.
- **Everything is logged on your PC.** **Settings > AI assistants > View activity log** lists every request and whether it was allowed.
- **Offline.** The connector is a small local program (`snipwell-mcp.exe`) that the assistant starts on your PC. It opens no network port and Snipwell never uploads anything. Snipwell is local-only by design and will never add a network connection. An image goes only to the assistant that asked for it, after you approve, and that assistant's own privacy terms then apply.
- **Only your captures folder.** Assistants can read saved captures in your Snipwell folder and nowhere else.

| ![Settings > AI assistants](docs/images/07-ai-assistants.png) | ![Consent prompt](docs/images/08-consent-prompt.png) |

![Connect buttons for Claude Desktop, Cursor and VS Code](docs/images/10-ai-connect.png)

More examples (prompts to try, tool calls with sample results, manual config, policy and error messages): [docs/EXAMPLES.md](docs/EXAMPLES.md).
|---|---|
| **Settings > AI assistants**: turn access on, choose how prompts work, and copy the setup for your assistant. | **The consent prompt**: every capture asks first. Allow once, allow for this session, or deny. |
| ![Activity log](docs/images/09-activity-log.png) | |
| **Activity log**: every request, and whether it was allowed, denied or refused. | |

**Set it up (about a minute):**

1. Open Snipwell, go to **Settings > AI assistants**, and turn on **Let AI assistants use Snipwell**.
2. Next to **Claude Desktop**, **Cursor** or **VS Code**, click **Connect**. Snipwell adds itself to that assistant's settings file on this PC, keeps everything else in it, and saves the old file as `.bak`. Assistants that aren't installed show **Not installed**. **Disconnect** removes only Snipwell.
3. Restart the assistant, ask it to take a screenshot, and approve the Snipwell prompt.

Connecting doesn't turn on the switch in step 1, and captures only work while it's on. For any other local MCP client, including ones that run a local AI model, click **Copy config** and paste the snippet into that client's MCP settings. For Claude Code, click **Copy Claude Code command** and run it in a terminal. You can also do this from a terminal: `snipwell-mcp --connect cursor` (or `claude`, `vscode`), `--disconnect`, `--status` and `--print-config`.

If Snipwell can't change a settings file (for example one that contains comments), it leaves the file alone and tells you; use **Copy config** instead. With the Microsoft Store version, open Claude Desktop or VS Code once before clicking Connect so their settings file exists.

If you prefer to edit the config yourself, the command is `snipwell-mcp.exe` for the Microsoft Store version, or `%LOCALAPPDATA%\Programs\Snipwell\snipwell-mcp.exe` for the installer version. For example, Claude Desktop:

```json
{ "mcpServers": { "snipwell": { "command": "C:\\Users\\you\\AppData\\Local\\Programs\\Snipwell\\snipwell-mcp.exe" } } }
```


### Claude Desktop, Claude Code and GitHub Copilot: setup by assistant

Whichever way you connect, first turn on **Let AI assistants use Snipwell** in **Settings > AI assistants**. Every capture still asks you first.

**Claude Desktop: install the .mcpb (easiest)**

1. Download [snipwell-1.3.2.mcpb](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.2/snipwell-1.3.2.mcpb) (3.4 MB) from the [v1.3.2 release](https://github.com/KrishnaDistributedcomputing/snipwell/releases/tag/v1.3.2).
2. Double-click it, or drag it onto Claude Desktop, and click **Install**. The package contains Snipwell's connector (`snipwell-mcp.exe`, the same file the 1.3.2 installer installs), so you don't need to type a path.
3. Restart Claude Desktop if it asks, then ask Claude to take a screenshot and approve the Snipwell prompt.

You can check the download first: `Get-FileHash .\snipwell-1.3.2.mcpb -Algorithm SHA256` should give `f7adfdf4cfedc42aaf81ec2ac05cc78bb8075c11a04ed9e3b2af6875be872b6b`.

**Claude Desktop: edit the config instead**

Open **Settings > Developer > Edit Config** (`claude_desktop_config.json`), add Snipwell, then quit and restart Claude Desktop:

```json
{
  "mcpServers": {
    "snipwell": { "command": "C:\\Users\\you\\AppData\\Local\\Programs\\Snipwell\\snipwell-mcp.exe" }
  }
}
```

Replace `you` with your Windows user name. For the Microsoft Store version, use `"command": "snipwell-mcp.exe"`. Or click **Connect** next to Claude Desktop in Snipwell's settings.

**Claude Code**

In PowerShell, from any folder:

```powershell
claude mcp add snipwell -- "$env:LOCALAPPDATA\Programs\Snipwell\snipwell-mcp.exe"
```

For the Microsoft Store version, run `claude mcp add snipwell -- snipwell-mcp.exe`. Then run `claude mcp list` to check that `snipwell` is listed, and start Claude Code.

**GitHub Copilot in VS Code**

1. Install the [Snipwell extension](https://marketplace.visualstudio.com/items?itemName=krishna-venkataraman.snipwell) (`krishna-venkataraman.snipwell`). It registers Snipwell's connector as an MCP server in VS Code by itself; **MCP: List Servers** shows it. See the [picture guide](docs/INSTALL-VSCODE-EXTENSION.md).
2. Or add Snipwell by hand in the workspace file `.vscode/mcp.json` (or your user `mcp.json`, through **MCP: Open User Configuration**):

```json
{
  "servers": {
    "snipwell": {
      "type": "stdio",
      "command": "C:\\Users\\you\\AppData\\Local\\Programs\\Snipwell\\snipwell-mcp.exe"
    }
  }
}
```

3. Or install from the MCP registry: run **MCP: Browse MCP Servers** in VS Code (or search `@mcp snipwell` in the Extensions view), pick **Snipwell** (`io.github.KrishnaDistributedcomputing/snipwell`) and click **Install**. This works once Snipwell is listed in the registry.

Then open Copilot Chat, switch to **Agent** mode, and make sure the Snipwell tools are ticked in the tools list. Trust the workspace and the MCP server if VS Code asks. See [VS Code and Visual Studio security](docs/VSCODE-SECURITY.md).

**MCP registry**

Snipwell's registry name is `io.github.KrishnaDistributedcomputing/snipwell`. The registry entry points to the `.mcpb` package above, and [server.json](server.json) in this repository describes it.

**What an assistant can do:** list displays and windows, capture a display, a window or an area, read text with on-device OCR (including where each word is, or where a phrase appears), search, list and open your captures, and make new files from them: marked-up copies with arrows, boxes, numbered steps, callouts, spotlight, magnify, blur and redaction (it can black out email addresses, card numbers and similar text it finds), crops, resized copies and JPG or PNG exports. It can also compare two captures and point out what changed, and read colours. Marked-up copies are always new files; the original is never changed. An assistant can pick a window by its app (for example *"capture my Chrome window"*), by title, or as *"the window I'm working in"*. Window captures show only that window, even when other windows are on top of it. A minimized window is captured only if the assistant asks Snipwell to restore it; Snipwell restores it without switching to it, captures it after you approve, and minimizes it again.

**Snipwell only looks; it never takes control.** An assistant can't click, type, scroll or control any app through Snipwell, can't record video, can't change Snipwell's settings, and can't read files outside your captures folder.

**What assistants may do** (Settings > AI assistants):

- **Make new files from captures** (on): marked-up copies, exports and comparisons, saved in your captures folder and marked as made by an assistant.
- **Open a capture in Snipwell** (on): the assistant can ask Snipwell to show a capture in the editor or the Library.
- **Copy to my clipboard** (off): when on, Snipwell asks you every time.
- **Move captures an assistant made to the Recycle Bin** (off): when on, Snipwell asks you first.
- **Rename, tag or recycle my own captures** (off): when on, Snipwell asks you every time. Nothing is ever permanently deleted; files go to the Recycle Bin.

Organisations can block the feature with the Group Policy value `DisableAiAssistants = 1` (REG_DWORD) under `HKLM\SOFTWARE\Policies\Flick` (the key in the shipped Group Policy template) or `HKLM\SOFTWARE\Policies\Snipwell`. The same values under HKCU work too. From 1.3, each switch above can also be set by policy (`AllowCreate`, `AllowOpenInApp`, `AllowClipboardWrite`, `AllowDeleteOwnCaptures`, `AllowModifyUserCaptures`), and `AllowedTools` or `DisabledTools` can limit the tools assistants see.

## Quick start

1. Download and run the installer (see [the guide](docs/GUIDE.md#1-how-do-i-install-and-verify-snipwell)).
2. Press your Capture hotkey (shown on the Capture page, PrintScreen by default) and drag over the area you want.
3. The capture opens in the Editor. Annotate, then save a copy, copy it, or open its folder.

**Full step-by-step guide: [docs/GUIDE.md](docs/GUIDE.md)** · **Examples for AI assistants, setup, policy and errors: [docs/EXAMPLES.md](docs/EXAMPLES.md)**

**History of screen capture and the shift to AI agents: [docs/HISTORY.md](docs/HISTORY.md)**

## Verify the download

In PowerShell, in the folder where you saved the file:

```powershell
Get-FileHash .\Snipwell-Setup-1.3.18.exe -Algorithm SHA256
```

The hash should be:

```
69b59727f956a0b7ac092cccb1114315360bb8759909e039fe6b2f00b8e17c66
```

The same checksum is published as `Snipwell-Setup-1.3.18.exe.sha256` on the release page.

For the portable zip (52 MB, 54,840,017 bytes):

```powershell
Get-FileHash .\Snipwell-1.3.18-win-x64.zip -Algorithm SHA256
```

The hash should be:

```
5e5634c6467fb70b21c12c4ac9abf52b0104fab7125dfcc8f209f1e66c860ca5
```

The checksums are published with the release: [Snipwell-Setup-1.3.18.exe.sha256](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.18/Snipwell-Setup-1.3.18.exe.sha256) and [Snipwell-1.3.18-win-x64.zip.sha256](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.18/Snipwell-1.3.18-win-x64.zip.sha256).

## A note about SmartScreen

This installer is not yet code-signed. Windows SmartScreen may show "Windows protected your PC". If you downloaded it from this page and the checksum matches, click **More info**, then **Run anyway**.

## Privacy

Snipwell is offline. It has no telemetry, no account and no network connections. The only link to the internet is the LinkedIn link on the About page, which opens in your browser only when you click it. See [PRIVACY.md](PRIVACY.md).

**Clipboard.** Every image, text and colour copy from Snipwell is marked with Windows clipboard flags (`CanUploadToCloudClipboard` = 0) so Windows won't sync it to your other devices. **Settings > Keep captures in clipboard history** is on by default, so you can paste earlier copies with **Win+V** on this PC. Turn it off to exclude new copies from clipboard history as well, using `CanIncludeInClipboardHistory` = 0 and `ExcludeClipboardContentFromMonitorProcessing`.

## Connect

Created by [Krishna Venkataraman](https://www.linkedin.com/in/krishnavenk/), connect on LinkedIn.
