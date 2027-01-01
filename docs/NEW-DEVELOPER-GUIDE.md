# Snipwell for new developers: step-by-step guide

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

This guide takes a developer who has never used Snipwell from a fresh Windows PC to writing a spec with tagged screenshots in VS Code, and to letting an AI assistant take screenshots with their permission. Every step says **what to do**, **why** it matters, and **what you should see**.

It covers Snipwell 1.3.19 and the VS Code extension 0.2.3. If you only want to use the Snipwell app yourself, the [user guide](GUIDE.md) is shorter.

## Contents

1. [What Snipwell is, and how the pieces fit](#1-what-snipwell-is-and-how-the-pieces-fit)
2. [Install Snipwell](#2-install-snipwell)
3. [Turn on AI assistants](#3-turn-on-ai-assistants)
4. [Connect an AI client](#4-connect-an-ai-client)
5. [Your first capture by prompt, with consent](#5-your-first-capture-by-prompt-with-consent)
6. [The spec workflow in VS Code](#6-the-spec-workflow-in-vs-code)
7. [Where files live](#7-where-files-live)
8. [Troubleshooting](#8-troubleshooting)
9. [Give feedback](#9-give-feedback)

## 1. What Snipwell is, and how the pieces fit

**What it is.** Snipwell is a free, fully offline screen capture and screen recording app for Windows 10 and 11. It can capture a region, a window or the full screen, mark it up in an editor, and record to MP4. It also has a local connector that lets AI assistants take and read screenshots, but only with your permission.

**The pieces:**

| Piece | What it does | Why it matters to you |
| --- | --- | --- |
| **Snipwell app** (`Snipwell.exe`) | The window you use: Capture, Editor, Library, Settings. | You turn AI assistant access on and off in **Settings > AI assistants**. |
| **Rust core** (`snipwell_core.dll`) | Does the real work: capture, on-device text recognition (OCR), editing, the Library index, paths and settings. Both the app and the connector use it. | Captures made by the assistant land in the same folder and Library as yours. |
| **MCP connector** (`snipwell-mcp.exe`) | A small program with no window. An AI assistant starts it and talks to it over standard input and output (stdio), using the Model Context Protocol (MCP). | It opens no network port. It works even when the Snipwell app is closed. |
| **Consent prompt** | A Snipwell dialog that asks you before a capture. | Nothing is captured for an assistant until you choose **Allow once** or **Allow for this session**. **Deny** is the default. |
| **Captures folder** | Where images are saved. Default: `Pictures\Snipwell`. | Assistants can read image files only inside this folder (the sandbox). |
| **Audit log** (activity log) | A local text log of every assistant request and its outcome. | You can always check what an assistant asked for and whether it was allowed. |
| **VS Code extension** | Helps you write specs with tagged screenshots, and offers Snipwell to VS Code as an MCP server. | It never captures anything itself. |

```mermaid
flowchart LR
    subgraph Clients["AI assistants (MCP clients)"]
        A1["VS Code + Copilot<br/>(via the Snipwell extension)"]
        A2["Visual Studio 2022 17.14+"]
        A3["Claude Desktop, Cursor,<br/>other MCP clients"]
    end
    A1 & A2 & A3 <-->|"stdio, local only"| MCP["snipwell-mcp.exe<br/>(connector)"]
    subgraph PC["Your Windows PC"]
        MCP --> G["Safety layer:<br/>on/off switch, IT policy,<br/>tool switches, rate limits"]
        G --> C{"Consent prompt"}
        C -->|"allowed"| CORE["Rust core:<br/>capture, OCR, edit"]
        CORE --> SCR[("Screen and windows")]
        CORE --> LIB[("Captures folder<br/>(sandbox)")]
        MCP --> AUD[("Audit log")]
        APP["Snipwell app<br/>Settings > AI assistants"] -.->|"writes on/off switches"| SW[("mcp.json")]
        SW -.->|"read on every call"| G
        CORE --- APP
    end
```

**How a request flows.** Settings are read again on every call, so turning access off takes effect on the next request.

```mermaid
sequenceDiagram
    autonumber
    participant You
    participant AI as AI assistant
    participant MCP as snipwell-mcp.exe
    participant Core as Rust core
    You->>AI: "Capture my Notepad window"
    AI->>MCP: capture_window
    MCP->>MCP: Check policy, switch, tool list, rate limit
    MCP->>You: Consent prompt: "… wants to capture the window …"
    You-->>MCP: Allow once
    MCP->>Core: Capture that window
    Core-->>MCP: Image saved in the captures folder
    MCP->>MCP: Write an audit log line
    MCP-->>AI: Result and image
    AI-->>You: Description or answer
```

**The VS Code extension adds a second job: spec authoring.** You tag screenshots with an id, tags and a requirement, reference them in markdown specs, and generate a figure index. Copilot can find them with the extension's read-only tool **Find Snipwell spec images**.

```mermaid
flowchart LR
    CAP["Screenshot<br/>(Snipwell, file or clipboard)"] --> ADD["Add capture to spec:<br/>id, title, tags, requirement, notes"]
    ADD --> ST[("specs/assets/<id>.png<br/>+ <id>.png.snip.json")]
    ST --> REF["Reference in markdown:<br/>snip:id"]
    ST --> PAN["Spec images panel:<br/>by tag or requirement"]
    ST --> IDX["Figure index:<br/>specs/figures.md"]
    ST --> COP["Copilot:<br/>Find Snipwell spec images"]
```

## 2. Install Snipwell

**Step 2.1. Download and verify**

- **Do:** download `Snipwell-Setup-1.3.19.exe` from the [latest release](https://github.com/KrishnaDistributedcomputing/snipwell/releases/latest). In PowerShell, in that folder, run `Get-FileHash .\Snipwell-Setup-1.3.19.exe -Algorithm SHA256` and compare the result with the checksum on the release page.
- **Why:** the checksum proves the file you downloaded is the one that was published.
- **See:** a 64-character hash. If it is different, do not run the file.

**Step 2.2. Run the installer**

- **Do:** double-click the installer and follow it.
- **Why:** it needs no administrator rights and installs per user to `%LOCALAPPDATA%\Programs\Snipwell`. It includes the runtimes it needs.
- **See:** the installer is not code-signed yet, so Windows SmartScreen may show **Windows protected your PC**. If the checksum matched, click **More info**, then **Run anyway**. On a managed PC, ask IT instead of turning security features off.

**Step 2.3. Take one screenshot yourself**

- **Do:** press your Capture hotkey (PrintScreen by default; the Capture page shows the key really in use) and drag over an area.
- **Why:** this confirms the app works before you add assistants.
- **See:** the capture opens in the Editor, and the file is saved in `Pictures\Snipwell`.
- The Editor toolbar groups tools into **Edit**, **Annotate**, **View** and **File**. To hide private details, use **Blur** at 100% (a solid fill with square corners). **Save project** writes a separate `.kcap` file and keeps the original capture. See the [user guide](GUIDE.md#4-how-do-i-edit-and-annotate-a-capture).

## 3. Turn on AI assistants

**Step 3.1. Turn on the switch**

- **Do:** in Snipwell, open **Settings > AI assistants** and turn on **Let AI assistants use Snipwell**.
- **Why:** assistant access is off by default. While it is off, assistants still see the tools, but every call returns `ACCESS_OFF`.
- **See:** the switch is on. The same page shows the Connect buttons, the permission switches and **View activity log**.

![Settings > AI assistants](images/07-ai-assistants.png)

**Step 3.2. Decide what assistants may do**

- **Do:** review the permission switches on the same page.
- **Why:** some actions are riskier than looking. The defaults keep them off.
- **See:**

| Switch | Default | Behaviour when on |
| --- | --- | --- |
| Make new files from captures | On | Marked-up copies, exports and comparisons, saved in the captures folder. |
| Open a capture in Snipwell | On | The assistant can show a capture in the editor or Library. |
| Copy to my clipboard | Off | Snipwell asks you every time. |
| Move captures an assistant made to the Recycle Bin | Off | Snipwell asks you first. |
| Rename, tag or recycle my own captures | Off | Snipwell asks you every time. Nothing is permanently deleted. |

If your organisation has set `DisableAiAssistants`, the page shows that access is blocked by IT, and you cannot change it.

## 4. Connect an AI client

Connecting only tells the client where `snipwell-mcp.exe` is. It does not turn on the switch from step 3.

**Which path to `snipwell-mcp.exe`?**

| Install | Command to use |
| --- | --- |
| Installer (`Snipwell-Setup`) | `%LOCALAPPDATA%\Programs\Snipwell\snipwell-mcp.exe`, for example `C:\\Users\\you\\AppData\\Local\\Programs\\Snipwell\\snipwell-mcp.exe` in JSON |
| Microsoft Store (MSIX) | `snipwell-mcp.exe` (the app execution alias) |

**Step 4.0. Check the connector from a terminal (optional)**

- **Do:** run `& "$env:LOCALAPPDATA\Programs\Snipwell\snipwell-mcp.exe" --status`.
- **Why:** it shows which clients Snipwell can see and whether they are connected. `--print-config` prints a snippet for any client.
- **See:** JSON listing clients such as `claude-desktop`, `cursor` and `vscode`, each `connected`, `not_connected` or `not_installed`.

```mermaid
flowchart TD
    S["Choose your AI client"] --> V{"VS Code?"}
    V -->|yes| E["Install the Snipwell extension<br/>(or Connect in Snipwell settings)"]
    V -->|no| W{"Visual Studio 2022?"}
    W -->|yes| VS["Add snipwell to .mcp.json"]
    W -->|no| X{"Claude Desktop or Cursor?"}
    X -->|yes| C["Click Connect in<br/>Settings > AI assistants"]
    X -->|no| O["Copy config and paste<br/>into the client's MCP settings"]
```

### 4.1 VS Code with Copilot agent mode, using the extension

- **Do:**
  1. Install the Snipwell extension. Until it is on the Marketplace, download `snipwell-0.2.3.vsix` from the GitHub release and run **Extensions: Install from VSIX...** in the Command Palette (Ctrl+Shift+P).
  2. Open a folder or workspace, and trust it if VS Code asks. In Restricted Mode the extension does not offer Snipwell as an MCP server.
  3. Run **Snipwell: Check status**.
  4. Open Copilot Chat, choose **Agent** mode, open the tools list and make sure the Snipwell tools are ticked.
  5. If VS Code asks you to trust the MCP server "Snipwell", review it and trust it.
- **Why:** the extension registers `snipwell-mcp.exe` with VS Code through VS Code's official MCP API, so you do not have to edit `mcp.json`. It never bundles or downloads Snipwell.
- **See:** the extension page, and a status bar item at the bottom right showing **Snipwell AI: on**, **off**, **blocked by IT** or **not installed**.

![The Snipwell extension in VS Code](../vscode/media/docs/01-install.png)

Alternatively, click **Connect** next to **VS Code** in Snipwell's settings. That adds Snipwell to `%APPDATA%\Code\User\mcp.json`. If you use both, Snipwell may be listed twice, which is harmless.

If you prefer to configure VS Code by hand, VS Code uses `servers` and `"type": "stdio"`:

```json
{
  "servers": {
    "snipwell": { "type": "stdio", "command": "C:\\Users\\you\\AppData\\Local\\Programs\\Snipwell\\snipwell-mcp.exe" }
  }
}
```

For security settings in VS Code, see [VSCODE-SECURITY.md](VSCODE-SECURITY.md).

### 4.2 Visual Studio 2022 (17.14 or later)

- **Do:** create or edit `%USERPROFILE%\.mcp.json` (all solutions) or a solution-level file such as `<solution>\.mcp.json`, and add:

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

  Then open Copilot Chat, choose **Agent** mode, and enable the Snipwell tools in the tools list.
- **Why:** Visual Studio 2022 17.14 and later support MCP servers configured in `mcp.json` files. MCP tools are disabled by default in Visual Studio, so you enable them yourself.
- **See:** Snipwell in the tools list, and an **Allow** or **Confirm** prompt the first time Copilot calls a Snipwell tool. Details and security options: [VSCODE-SECURITY.md](VSCODE-SECURITY.md#8-visual-studio-2022).

### 4.3 Claude Desktop

- **Do:** click **Connect** next to **Claude Desktop** in **Settings > AI assistants**, or open **Settings > Developer > Edit Config** in Claude Desktop (`claude_desktop_config.json`) and add:

```json
{
  "mcpServers": {
    "snipwell": { "command": "C:\\Users\\you\\AppData\\Local\\Programs\\Snipwell\\snipwell-mcp.exe" }
  }
}
```

  Then quit Claude Desktop completely (including from the notification area) and start it again.
- **Why:** Connect keeps the other servers in the file and saves the old file as `.bak`. Clients read their MCP settings at start.
- **See:** Snipwell tools in Claude Desktop's tools list. With the Store version, open Claude Desktop once before clicking Connect so its settings file exists.

### 4.4 Cursor

- **Do:** click **Connect** next to **Cursor**, or add the same `mcpServers` snippet to `%USERPROFILE%\.cursor\mcp.json`. Restart Cursor, or open Cursor Settings > MCP and refresh.
- **Why:** Cursor uses the same `mcpServers` format as Claude Desktop.
- **See:** Snipwell listed in Cursor's MCP settings.

### 4.5 Other MCP clients

- **Do:** click **Copy config** in **Settings > AI assistants** and paste the snippet into the client's MCP settings. For Claude Code, click **Copy Claude Code command** and run it (`claude mcp add snipwell -- snipwell-mcp.exe`).
- **Why:** any client that can start a local stdio MCP server can use Snipwell. The command is always the path to `snipwell-mcp.exe`, with no arguments.
- **See:** `--print-config` prints `{"mcpServers":{"snipwell":{"command":...}}}` with the right command for your install.

## 5. Your first capture by prompt, with consent

**Step 5.1. List windows (no prompt)**

- **Do:** open Notepad, then ask your assistant: *"Use Snipwell to list my windows."*
- **Why:** listing windows (`list_windows`) does not capture anything, so no prompt appears.
- **See:** a list of open windows.

**Step 5.2. Ask for a capture**

- **Do:** ask: *"Capture my Notepad window and read the text in it."*
- **Why:** the assistant calls `capture_window` and then `read_text`. Snipwell asks you before the capture.
- **See:** a Snipwell prompt on top of other windows, saying which assistant wants what.

![The Snipwell consent prompt](images/08-consent-prompt.png)

**Step 5.3. Answer the prompt**

| Choice | What happens |
| --- | --- |
| **Allow once** | This one request goes ahead. The next request asks again. |
| **Allow for this session** | Later requests of the same kind do not ask again until the assistant disconnects. Never offered for the clipboard or for changing your own captures. |
| **Deny** (default) | Nothing is captured. Esc or closing the prompt also counts as Deny. |
| No answer | Denied after 60 seconds by default (`CONSENT_DENIED`). |

- **Do:** click **Allow once**.
- **Why:** you decide, every time, what leaves your screen.
- **See:** the assistant describes the Notepad window. The capture is saved in your captures folder, named like `Snipwell AI 2026-12-14 07-22-47 window.png`.

**Step 5.4. Try a denial**

- **Do:** ask for another capture and click **Deny**.
- **Why:** you should know what a denial looks like.
- **See:** the assistant is told you declined.

**Step 5.5. Check the activity log**

- **Do:** open **Settings > AI assistants > View activity log**, or in VS Code run **Snipwell: Show assistant activity log**.
- **Why:** every request, including denied and refused ones, is recorded locally in `%LOCALAPPDATA%\Snipwell\mcp-audit.log`.
- **See:** lines for the list, the allowed capture and the denied capture.

![Activity log](images/09-activity-log.png)

## 6. The spec workflow in VS Code

The idea: a spec often needs screenshots, and screenshots are hard to find again later. The extension gives each image a stable **id**, **tags** and a **requirement**, so you and Copilot can find it by meaning, not by file name.

![The getting started walkthrough](../vscode/media/docs/02-walkthrough.png)

Open the walkthrough with **Snipwell: Open getting started walkthrough**, or the help page with **Snipwell: Open help**.

**Step 6.1. Open a workspace**

- **Do:** open the folder that holds your specs (**File > Open Folder**), and trust it.
- **Why:** spec images live in the workspace. Write commands are off in Restricted Mode.
- **See:** the folder in the Explorer, and a **Snipwell** icon in the Activity Bar.

**Step 6.2. Capture**

- **Do:** take screenshots with Snipwell (PrintScreen), or have any image files ready.
- **Why:** the extension adds images; it does not capture.
- **See:** the files in `Pictures\Snipwell`, or in your own folder.

**Step 6.3. Add the capture to the spec and tag it**

- **Do:** run **Snipwell: Add capture to spec**. Pick a recent Snipwell capture, an image file or (on Windows) the clipboard image. Then enter an **id** (lower-case letters, digits and single hyphens, for example `login-error`), a **title**, **tags**, a **feature or requirement ID** and **notes**.
- **Why:** the id is how you refer to the image later. Tags and the requirement let you group and search.
- **See:** the image copied to `specs/assets/<id>.png`, with `<id>.png.snip.json` beside it. The original capture stays where it was.

| | |
| --- | --- |
| ![Choosing the image](../vscode/media/docs/03-add-capture.png) | ![Entering the id](../vscode/media/docs/04-tag-metadata.png) |
| Choose the image. | Step 1 of 5: the stable id. Title, tags, requirement and notes follow. |

**Step 6.4. Reference it in the spec**

- **Do:** in a markdown spec, type `snip:` and choose the id, or right-click the image in the **Spec images** panel and choose **Insert spec image reference**.
- **Why:** the reference is a normal markdown image with the title `"snip:<id>"`, so it renders on GitHub and elsewhere, and the extension can find it.
- **See:** a line like:

```markdown
![Login error](assets/login-error.png "snip:login-error")
```

| | |
| --- | --- |
| ![snip: completion](../vscode/media/docs/06-completion.png) | ![Hover thumbnail](../vscode/media/docs/07b-hover-thumbnail.png) |
| Typing `snip:` lists the ids. | Hovering shows the thumbnail and metadata. Ctrl+Click opens the image. |

A misspelled or deleted id is flagged as a warning:

![Diagnostics for an unknown id](../vscode/media/docs/08-diagnostics.png)

**Step 6.5. Organise in the Spec images panel**

- **Do:** click the **Snipwell** icon in the Activity Bar. Group by tag or by requirement, filter, preview, edit metadata, rename an id or delete an image.
- **Why:** the panel shows every spec image in one place.
- **See:** the tree grouped by tag. Renaming an id updates references in markdown after you confirm. Deleting moves the image and metadata to the Recycle Bin after you confirm.

![Spec images panel grouped by tag](../vscode/media/docs/05-panel.png)

**Step 6.6. Generate the figure index**

- **Do:** run **Snipwell: Generate figure index**.
- **Why:** it gives reviewers a table of every figure, its tags, requirement and where it is used.
- **See:** `specs/figures.md` with a table between `<!-- snipwell-figure-index:start -->` and `<!-- snipwell-figure-index:end -->`. Running it again updates only that part.

![Figure index](../vscode/media/docs/09-figure-index.png)

**Step 6.7. Ask Copilot**

- **Do:** in Copilot Chat **Agent** mode, ask: *"Find the screenshots tagged login."* or *"Which spec images cover REQ-12? Give me the markdown to insert them."*
- **Why:** the extension adds a read-only tool, **Find Snipwell spec images** (`snipwell_findSpecImages`), which filters by tag, requirement or text and returns ready-to-paste references.
- **See:** Copilot asks to use the tool (unless you allowed it before), then lists the matching images with ids, tags and references.

![The help page](../vscode/media/docs/10-help.png)

## 7. Where files live

| What | Where |
| --- | --- |
| Snipwell program and `snipwell-mcp.exe` (installer) | `%LOCALAPPDATA%\Programs\Snipwell` |
| Captures (default) | `Pictures\Snipwell` (can be changed with `save_folder` in settings) |
| Snipwell's own tags for a capture | `<image>.kcap.json` next to the image (older files: `.flick.json`) |
| App settings | `%APPDATA%\Snipwell\settings.toml` |
| AI assistant switches | `%APPDATA%\Snipwell\mcp.json` |
| Audit log | `%LOCALAPPDATA%\Snipwell\mcp-audit.log` (rotated to `mcp-audit.log.1` at 5 MB) |
| Spec images and metadata (extension) | `<workspace>/specs/assets/<id>.png` and `<id>.png.snip.json` (setting `snipwell.specAssetsFolder`) |
| Figure index (extension) | `<workspace>/specs/figures.md` (setting `snipwell.specIndexFile`) |
| VS Code MCP config | `%APPDATA%\Code\User\mcp.json` or `<workspace>/.vscode/mcp.json` |
| Visual Studio MCP config | `%USERPROFILE%\.mcp.json`, `<solution>\.vs\mcp.json`, `<solution>\.mcp.json`, `<solution>\.vscode\mcp.json`, `<solution>\.cursor\mcp.json` |
| Claude Desktop config | `claude_desktop_config.json` (Claude Desktop > Settings > Developer > Edit Config) |
| Cursor config | `%USERPROFILE%\.cursor\mcp.json` |

Note the two sidecar formats: `.kcap.json` is written by Snipwell for its own tags; `.snip.json` is written by the VS Code extension for spec metadata.

## 8. Troubleshooting

| Problem | What to do |
| --- | --- |
| The assistant does not see Snipwell | Check it is connected (step 4.0), restart the client completely, and check the command path for your install. |
| `ACCESS_OFF` | Turn on **Let AI assistants use Snipwell** (step 3). |
| `POLICY_BLOCKED` | IT turned assistant access off with `DisableAiAssistants`. Ask your administrator. |
| `TOOL_DISABLED` | That tool or its group switch is off, by you or by policy. |
| `CONSENT_DENIED` | You denied the prompt, or it timed out. Look for the prompt, which can be on another screen. |
| `RATE_LIMITED` | Too many requests in a minute. Wait a moment. |
| `TARGET_MINIMIZED` / `TARGET_NOT_FOUND` | Restore the window, or ask the assistant to list windows first. |
| No Snipwell tools in VS Code | Trust the workspace, use Agent mode, tick the tools, and check **MCP: List Servers**. |
| "Open a folder or workspace first" | Open a folder; spec images live in the workspace. |
| A spec command says the workspace is in Restricted Mode | Trust the workspace. |

More: [TROUBLESHOOTING.md](TROUBLESHOOTING.md) and the extension help page (`vscode/media/help/help.md`).

## 9. Give feedback

- **Found a bug?** [Open a bug report](https://github.com/KrishnaDistributedcomputing/snipwell/issues/new/choose). Include your Snipwell version, the extension version if it is involved, Windows build, the steps, the AI assistant and its version, and activity log lines with private details removed.
- **Want something new?** Open a feature request. **Just want to say something?** Use the general feedback form.
- Do not attach screenshots that contain personal information.
- Security problems: do not use a public issue. See [SECURITY.md](SECURITY.md).

Details: [FEEDBACK.md](FEEDBACK.md).
