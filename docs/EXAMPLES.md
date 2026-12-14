# Snipwell examples

Practical examples for using Snipwell 1.2 with an AI assistant: what to ask, what the assistant sends, how to set up a client, how administrators can turn the feature off, and what each error means.

Everything here runs on your PC. Snipwell's connector (`snipwell-mcp.exe`) is a local program that your assistant starts. It opens no network port, and every capture shows a Snipwell prompt that you answer first.

- [1. Things you can ask your assistant](#1-things-you-can-ask-your-assistant)
- [2. Tool calls and sample results](#2-tool-calls-and-sample-results)
- [3. Setting up a client](#3-setting-up-a-client)
- [4. Administrator policy](#4-administrator-policy)
- [5. Errors and what to do](#5-errors-and-what-to-do)

Before you start: turn on **Snipwell > Settings > AI assistants > Let AI assistants use Snipwell**. It is off by default, and connecting an assistant doesn't turn it on.

## 1. Things you can ask your assistant

Write these the way you normally talk. The assistant picks the Snipwell tool, and Snipwell asks you before anything is captured.

| You say | What the assistant does |
| --- | --- |
| "Capture the Invoice window." | `capture_window` with `title: "Invoice"` |
| "Screenshot the window I'm working in." | `capture_window` with `target: "active"` (Snipwell's own windows are skipped) |
| "Take a screenshot of my Chrome window." | `capture_window` with `app: "chrome"`; other Chrome windows are listed in the result |
| "Restore and capture the minimized Notepad window." | `capture_window` with `app: "notepad"` and `restore: true` |
| "What windows do I have open?" | `list_windows` |
| "Capture my second monitor." | `list_displays`, then `capture_screen` with `display: 2` |
| "Capture the top-left 800 by 600 area of my screen." | `capture_region` with `x: 0, y: 0, width: 800, height: 600` |
| "Read the error message in that window." | `capture_window` with `ocr: true`, or `read_text` on a saved capture |
| "Show me my last five screenshots." | `list_recent_captures` with `limit: 5` |
| "Open yesterday's invoice capture again." | `list_recent_captures` with `query`, then `get_capture` |
| "Draw an arrow at the Save button and blur the email address." | `annotate_capture` with an `arrow` and a `blur` |

Tips:
- If more than one window could match, ask for `list_windows` first and then name the exact window.
- Minimized windows are refused unless you ask to restore them. Snipwell restores the window without switching to it, captures it after you approve, and minimizes it again.
- Use **Allow for this session** in the prompt if you're about to ask for several captures of the same app.

## 2. Tool calls and sample results

These are MCP `tools/call` requests as an assistant sends them, with the results Snipwell 1.2 returned in testing. The window results come from a made-up sample window ("Snipwell Sample A - Invoice 1042"). Image content is shortened to `...`.

Snipwell 1.2 has nine tools: `list_displays`, `list_windows`, `capture_screen`, `capture_window`, `capture_region`, `read_text`, `list_recent_captures`, `get_capture` and `annotate_capture`.

### list_windows

```json
{ "jsonrpc": "2.0", "id": 2, "method": "tools/call",
  "params": { "name": "list_windows", "arguments": { "filter": "Snipwell Sample" } } }
```

`filter` is optional and matches part of the title or app name (case-insensitive). Windows are listed front to back. `active_window_id` is the window you're working in, or `null` if none of the listed windows is active.

```json
{
  "windows": [
    { "window_id": "0x252F56", "title": "Snipwell Sample B - Cover", "app": "powershell.exe", "pid": 34152,
      "x": 459, "y": 300, "width": 482, "height": 291, "minimized": false },
    { "window_id": "0x1639A6", "title": "Snipwell Sample A - Invoice 1042", "app": "powershell.exe", "pid": 51452,
      "x": 159, "y": 150, "width": 882, "height": 511, "minimized": false }
  ],
  "active_window_id": null
}
```

### capture_window

Give **exactly one** of `window_id`, `title`, `app` or `target`. Optional: `restore` (default `false`), `max_edge` (256-4096, the size of the returned image; the saved copy is always full size), `save` (save to the Library; default is your setting) and `ocr` (also return recognised text).

**By window_id** (from `list_windows`). This window was partly covered by another window, and the image shows only the window itself:

```json
{ "name": "capture_window", "arguments": { "window_id": "0x1639A6" } }
```

```json
{
  "source": "window",
  "selector": "window_id=0x1639A6",
  "matched": "window_id",
  "window_id": "0x1639A6",
  "title": "Snipwell Sample A - Invoice 1042",
  "app": "powershell.exe",
  "pid": 51452,
  "method": "window_content",
  "restored": false,
  "width": 882, "height": 511,
  "returned_width": 882, "returned_height": 511,
  "saved_to_library": true,
  "capture_id": "2026-12/Snipwell AI 2026-12-14 05-30-56 window.png"
}
```

The result also contains the PNG as an image content block. `method` is `window_content` when Windows.Graphics.Capture was used (only the window's own pixels). It is `screen` if Snipwell had to fall back to copying the screen at the window's position, in which case windows on top can show in the image.

**By title** (part of the title or app name, first match front to back):

```json
{ "name": "capture_window", "arguments": { "title": "Invoice" } }
```

The result has `"selector": "title=\"Invoice\""` and `"matched": "title"`.

**By app** (process name, case-insensitive, `.exe` optional). The front-most matching window is captured and the other matches are listed:

```json
{ "name": "capture_window", "arguments": { "app": "powershell" } }
```

```json
{
  "source": "window",
  "selector": "app=\"powershell\"",
  "matched": "app_exact",
  "window_id": "0x252F56",
  "title": "Snipwell Sample B - Cover",
  "app": "powershell.exe",
  "method": "window_content",
  "restored": false,
  "other_matches": [
    { "window_id": "0x1639A6", "title": "Snipwell Sample A - Invoice 1042", "app": "powershell.exe", "minimized": false }
  ],
  "width": 482, "height": 291,
  "saved_to_library": true,
  "capture_id": "2026-12/Snipwell AI 2026-12-14 05-30-57 window.png"
}
```

`matched` is `app_exact` when the process name matched exactly, or `app_partial` when only part of it matched (for example `"app": "power"`).

**The active window:**

```json
{ "name": "capture_window", "arguments": { "target": "active" } }
```

Snipwell captures the foreground window (`"matched": "foreground"`). If the foreground window is one of Snipwell's own windows or can't be used, it captures the front-most visible window instead (`"matched": "front_most"`). The prompt always names the window, so you can deny it if it's the wrong one. `target` accepts only `"active"`.

**A minimized window, with restore:**

```json
{ "name": "capture_window", "arguments": { "window_id": "0x1C39A0", "restore": true } }
```

The prompt says `... "Snipwell Sample A - Invoice 1042 (minimized; Snipwell will restore it briefly)"`. After you approve:

```json
{
  "source": "window",
  "selector": "window_id=0x1C39A0",
  "matched": "window_id",
  "title": "Snipwell Sample A - Invoice 1042",
  "method": "window_content",
  "restored": true,
  "width": 682, "height": 411,
  "saved_to_library": true,
  "capture_id": "2026-12/Snipwell AI 2026-12-14 05-35-26 window.png"
}
```

The window is minimized again afterwards. If you deny the prompt, the window isn't restored at all. Without `restore: true`, a minimized window is refused (see [errors](#5-errors-and-what-to-do)).

### list_displays and capture_screen

```json
{ "name": "list_displays", "arguments": {} }
```

Each display has `id`, `name`, `primary`, `x`, `y`, `width`, `height` and `scale_percent`.

```json
{ "name": "capture_screen", "arguments": { "display": 1, "max_edge": 1568 } }
```

`display` is the `id` from `list_displays`. `0` captures all displays as one image, and leaving it out captures the primary display. The result has `"source"`, size fields, `saved_to_library` and `capture_id`, plus the image.

### capture_region

```json
{ "name": "capture_region", "arguments": { "x": 0, "y": 0, "width": 800, "height": 600 } }
```

Coordinates are virtual-screen pixels (see the display positions in `list_displays`). `width` and `height` must be between 1 and 16384.

### read_text

```json
{ "name": "read_text", "arguments": { "capture_id": "2026-12/Snipwell AI 2026-12-14 05-30-56 window.png" } }
```

```json
{ "capture_id": "2026-12/Snipwell AI 2026-12-14 05-30-56 window.png",
  "text": "INVOICE 1042\nCustomer: Jordan Sample\nEmail: jordan@example.com\n..." }
```

You can give `path` instead of `capture_id`, but only for images inside your Snipwell captures folder. Any other path is refused. Text recognition uses Windows' on-device OCR.

### list_recent_captures and get_capture

```json
{ "name": "list_recent_captures", "arguments": { "limit": 5, "query": "Invoice" } }
```

Returns `{ "captures": [ { "capture_id", "file_name", "modified", "bytes" }, ... ] }`, newest first. `limit` is 1-50 (default 10).

```json
{ "name": "get_capture", "arguments": { "capture_id": "2026-12/Snipwell AI 2026-12-14 05-30-56 window.png", "max_edge": 1024 } }
```

Returns the image plus `{ "capture_id", "width", "height", "returned_width", "returned_height" }`. If **Also ask before an assistant opens saved captures** is on, you're asked first.

### annotate_capture

```json
{ "name": "annotate_capture", "arguments": {
  "capture_id": "2026-12/Snipwell AI 2026-12-14 05-30-56 window.png",
  "annotations": [
    { "type": "blur", "x": 30, "y": 200, "width": 560, "height": 60 },
    { "type": "box", "x": 30, "y": 300, "width": 340, "height": 60, "color": "yellow" },
    { "type": "arrow", "x1": 600, "y1": 420, "x2": 380, "y2": 330 },
    { "type": "text", "x": 600, "y": 430, "text": "Total due", "size": 24 },
    { "type": "highlight", "x": 30, "y": 80, "width": 300, "height": 50, "color": "#FFD100" }
  ] } }
```

Coordinates are in the capture's own pixels. Colours are `#RRGGBB` or `red`, `yellow`, `green`, `blue`, `black`, `white` and `orange` (default: Snipwell red). `blur` pixelates and blurs the area so the text can't be read, in the image and in the saved copy. The original is kept and a new annotated copy is saved. The result has `capture_id` (the new copy) and `source_capture_id`. You can send 1-100 annotations per call.

## 3. Setting up a client

### One click

**Snipwell > Settings > AI assistants** has **Connect** and **Disconnect** for Claude Desktop, Cursor and VS Code, and **Copy config** / **Copy Claude Code command** for other clients.

![Connect buttons in Settings > AI assistants](images/10-ai-connect.png)

### From a terminal

With the Microsoft Store version the command is `snipwell-mcp`. With the installer version, use `%LOCALAPPDATA%\Programs\Snipwell\snipwell-mcp.exe`.

```powershell
snipwell-mcp --status
```

```json
{
  "command": "snipwell-mcp.exe",
  "clients": [
    { "client": "claude-desktop", "name": "Claude Desktop", "status": "not_connected", "message": "Not connected" },
    { "client": "cursor", "name": "Cursor", "status": "not_connected", "message": "Not connected" },
    { "client": "vscode", "name": "VS Code", "status": "not_installed", "message": "Not installed" }
  ]
}
```

`status` is `connected`, `not_connected` or `not_installed`.

```powershell
snipwell-mcp --connect cursor      # also: claude (or claude-desktop), vscode (or code)
```

```json
{
  "client": "cursor",
  "name": "Cursor",
  "status": "connected",
  "path": "C:\\Users\\you\\.cursor\\mcp.json",
  "backup": "C:\\Users\\you\\.cursor\\mcp.json.bak",
  "message": "Added Snipwell to Cursor. Restart Cursor, or open Cursor Settings > MCP and refresh. ..."
}
```

Connect adds only a `snipwell` entry, keeps every other server and setting in the file, and saves the previous file as `.bak`. If the file isn't valid JSON (for example it contains comments), Snipwell leaves it alone and returns `"status": "error"`.

```powershell
snipwell-mcp --disconnect cursor   # removes only the snipwell entry
snipwell-mcp --print-config        # snippet for any other MCP client
snipwell-mcp --connect claude --command "C:\Tools\snipwell-mcp.exe"   # use a specific path
```

`--print-config` prints:

```json
{
  "mcpServers": {
    "snipwell": {
      "command": "snipwell-mcp.exe"
    }
  }
}
```

### By hand

Replace `snipwell-mcp.exe` with the full path to `snipwell-mcp.exe` if you used the installer, and remember that JSON needs `\\` in paths.

**Claude Desktop**: Settings > Developer > Edit Config (`claude_desktop_config.json`), then quit and restart Claude Desktop:

```json
{
  "mcpServers": {
    "snipwell": { "command": "snipwell-mcp.exe" }
  }
}
```

**Cursor**: `%USERPROFILE%\.cursor\mcp.json` (or Cursor Settings > MCP):

```json
{
  "mcpServers": {
    "snipwell": { "command": "snipwell-mcp.exe" }
  }
}
```

**VS Code**: `%APPDATA%\Code\User\mcp.json` (or a workspace `.vscode\mcp.json`, or run **MCP: Add Server**), then use Copilot Chat in Agent mode. VS Code uses `servers` instead of `mcpServers`:

```json
{
  "servers": {
    "snipwell": { "type": "stdio", "command": "snipwell-mcp.exe" }
  }
}
```

**Claude Code**:

```powershell
claude mcp add snipwell -- snipwell-mcp.exe
```

## 4. Administrator policy

To block AI assistant access for everyone on a PC, set `DisableAiAssistants` (DWORD) to `1`. Snipwell's connector checks both of these keys, under HKLM (machine) and HKCU (user):

- `SOFTWARE\Policies\Snipwell`
- `SOFTWARE\Policies\Flick` (the key used by the shipped ADMX template and Snipwell's other policies)

```powershell
# Block AI assistants for all users (run as administrator)
New-Item -Path 'HKLM:\SOFTWARE\Policies\Snipwell' -Force | Out-Null
New-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Snipwell' -Name DisableAiAssistants -Value 1 -PropertyType DWord -Force

# Check it
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Snipwell' -Name DisableAiAssistants

# Remove the block
Remove-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Snipwell' -Name DisableAiAssistants
```

As a `.reg` file:

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Snipwell]
"DisableAiAssistants"=dword:00000001
```

With Group Policy, copy `packaging/admx/Flick.admx` and its `.adml` to your PolicyDefinitions folder and enable **Block AI assistant access**. While the policy is on, every tool returns *"AI assistant access to Snipwell is turned off by your organisation's policy."* and the request is logged as `blocked_by_policy`. The user can't override it in Settings.

The other Snipwell policies in the ADMX (`DisableRecording`, `ForceSaveFolder`, `ForceAuditLog`, `DisableHistory`, `MaxHistoryRetentionDays`, `DisableStartWithWindows`, `DisableNetwork`) are read from `SOFTWARE\Policies\Flick` only. See [SECURITY.md](../SECURITY.md).

## 5. Errors and what to do

Snipwell returns errors as a tool result marked `isError: true` with a plain message. Badly formed arguments are rejected as MCP protocol errors (invalid params). Every request is also recorded in **Settings > AI assistants > View activity log** with an outcome; the outcome is shown in brackets.

| Message (or start of it) | Outcome | What to do |
| --- | --- | --- |
| Snipwell's AI assistant access is turned off. Ask the person at this PC to turn it on... | `access_off` | Turn on **Let AI assistants use Snipwell** in Settings > AI assistants. |
| AI assistant access to Snipwell is turned off by your organisation's policy. | `blocked_by_policy` | An administrator set `DisableAiAssistants`. Ask them; it can't be changed in Snipwell. |
| The person at this PC declined this request (or did not answer in time). | `denied` | You chose Deny, or nobody answered within 60 seconds. Ask again and approve the prompt. |
| Too many requests. Try again in N seconds. / Too many captures. Try again in N seconds. | `rate_limited` | Wait, or raise **Captures per minute** in Settings. |
| Say which window to capture: give one of window_id, title, app ... or target: "active". | `refused` | Give exactly one selector. |
| Give only one of window_id, title, app or target (got ...). | `refused` | Remove the extra selectors. |
| failed to deserialize parameters: unknown variant ... expected `active` | (protocol error) | `target` accepts only `"active"`. |
| The window "..." is minimized. ... call capture_window again with restore: true ... | `refused` | Restore the window yourself, or ask again with `restore: true`. |
| No open window has window_id .... Window ids change when windows close; call list_windows... | `refused` | Call `list_windows` and use a current id. |
| No open window matches that title. / No open window belongs to an app matching ... | `refused` | Check `list_windows`; try a shorter title or the app name. |
| There is no active window to capture (no visible, non-minimized window). | `refused` | Click the window you want first, or name it with `title` or `app`. |
| There is no display N. Call list_displays. | (not logged) | Use an `id` from `list_displays`. |
| width and height must be between 1 and 16384 | (protocol error) | Fix the `capture_region` size. |
| give between 1 and 100 annotations | (protocol error) | Send 1-100 annotations. |
| access denied: only files inside the Snipwell captures folder can be read | `refused` | Use a `capture_id` or a file in your Snipwell folder. |
| device, UNC and network paths are not allowed | `refused` | Use a local file in your Snipwell folder. |
| file not found in the Snipwell captures folder | `refused` | Call `list_recent_captures` for current ids. |
| only PNG, JPEG, GIF and BMP images can be read / file is larger than 64 MB | `refused` | Use a supported, smaller image. |
| Capture failed: ... / Text recognition failed: ... / Annotation failed: ... | `error` | Try again. If the window is protected from capture (some apps block screenshots), capture can't work. |

**Setup errors** (from Connect or `--connect`):

| Message | What to do |
| --- | --- |
| The ... config file is not valid JSON (...), so Snipwell did not change it. | The file may contain comments. Fix it, or use **Copy config** and add Snipwell by hand. |
| Claude Desktop has no settings file yet. Open Claude Desktop once ... then click Connect again | Open Claude Desktop (Settings > Developer > Edit Config) once so the file exists. |
| Not installed | Snipwell couldn't find that assistant's settings folder. Install the assistant, or use **Copy config**. |
