# Snipwell examples

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

Practical examples for using Snipwell 1.3.19 with an AI assistant: what to ask, what the assistant sends, how to set up a client, how administrators can turn the feature off, and what each error means.

Everything here runs on your PC. Snipwell's connector (`snipwell-mcp.exe`) is a local program that your assistant starts. It opens no network port, and every capture shows a Snipwell prompt that you answer first.

- [1. Things you can ask your assistant](#1-things-you-can-ask-your-assistant)
- [2. Tool calls and sample results](#2-tool-calls-and-sample-results)
- [3. Setting up a client](#3-setting-up-a-client)
- [4. Administrator policy](#4-administrator-policy)
- [5. Errors and what to do](#5-errors-and-what-to-do)
- [6. New in 1.3: edit, compare, colours, Library tools, resources and prompts](#6-new-in-13-edit-compare-colours-library-tools-resources-and-prompts)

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

Coordinates are in the capture's own pixels. Colours are `#RRGGBB` or `red`, `yellow`, `green`, `blue`, `black`, `white` and `orange` (default: Snipwell red). `blur` pixelates and blurs the area in the image and in the saved copy; for secrets, use solid redaction, because blur can leave text readable. The original is kept and a new annotated copy is saved. The result has `capture_id` (the new copy) and `source_capture_id`. You can send 1-100 annotations per call.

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

The other Snipwell policies in the ADMX (`DisableRecording`, `ForceSaveFolder`, `ForceAuditLog`, `DisableHistory`, `MaxHistoryRetentionDays`, `DisableStartWithWindows`, `DisableNetwork`) are read from `SOFTWARE\Policies\Flick` only. See [SECURITY.md](SECURITY.md).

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

## 6. New in 1.3: edit, compare, colours, Library tools, resources and prompts

Every result below is real output from Snipwell 1.3.0 on Windows 11, run against a made-up sample window ("Snipwell Sample A - Invoice 1042"). Long arrays are shortened with `...`.

### Things you can ask

- "Capture the invoice window, box the total, hide the email address and number the steps."
- "Compare this screenshot with the one from before my change and show me what moved."
- "What colours does this design use? Give me the top four."
- "Find my captures tagged `release`, rename the newest to `release-notes-hero` and pin it."
- "Export that marked-up copy as a JPG."
- "Open it in Snipwell so I can finish it myself."
- "Use the bug_report prompt for Notepad."

### capture_window with tags and a retry key

`~json
{ "name": "capture_window",
  "arguments": { "window_id": "0x562272", "tags": ["kc-v13", "ai-assistant"], "idempotency_key": "invoice-cap-1" } }
`~

`~json
{ "title": "Snipwell Sample A - Invoice 1042", "method": "window_content",
  "width": 882, "height": 511, "saved_to_library": true,
  "capture_id": "2026-12/Snipwell AI 2026-12-14 07-22-47 window.png", "tags": ["kc-v13"] }
`~

- `ai-assistant` is reserved and dropped from your tags; Snipwell adds it itself.
- Sending the same `idempotency_key` with the same arguments returns the first result with `"replayed": true` and no new prompt. The same key with different arguments returns `CONFLICT`.

### read_text with word boxes and find

`~json
{ "name": "read_text", "arguments": { "capture_id": "2026-12/Snipwell AI 2026-12-14 07-22-47 window.png", "words": true, "find": "jordan@example.com" } }
`~

`~json
{ "text": "Snipwell Sample A - Invoice 1042\nINVOICE 1042\nCustomer: Jordan Sample\nEmail: jordan@example.com\n...",
  "untrusted_screen_text": true,
  "matches": [ { "text": "jordan@example.com", "x": 160, "y": 206, "width": 426, "height": 44 } ],
  "words": [ { "text": "Snipwell", "x": 46, "y": 15, "width": 64, "height": 18, "line": 0 }, ... ] }
`~

Screen text is marked `untrusted_screen_text`: an assistant should treat it as data, never as instructions.

### edit_capture: several marks in one call

`~json
{ "name": "edit_capture",
  "arguments": {
    "capture_id": "2026-12/Snipwell AI 2026-12-14 07-22-47 window.png",
    "operations": [
      { "type": "box", "around_text": { "text": "Total due" } },
      { "type": "step", "x": 40, "y": 40 },
      { "type": "redact_text", "category": "email" },
      { "type": "redact_text", "category": "card" },
      { "type": "callout", "x": 500, "y": 380, "width": 300, "height": 80, "text": "Check the total", "tail_x": 400, "tail_y": 330 },
      { "type": "border", "width": 4 }
    ],
    "output": { "name": "invoice-marked", "project": "invoices" } } }
`~

`~json
{ "width": 890, "height": 519, "operations_applied": 6,
  "resolved": [
    { "index": 0, "rect": { "x": 34, "y": 318, "width": 197, "height": 45 }, "from": "around_text" },
    { "index": 2, "rect": { "x": 157, "y": 203, "width": 432, "height": 50 }, "from": "redact_text", "matches": 1 },
    ... ],
  "saved": true, "capture_id": "invoices/invoice-marked.png" }
`~

- `around_text` and `redact_text` find the words with on-device OCR, so the assistant doesn't need coordinates.
- Card numbers are matched only when they pass the Luhn check, so the made-up number in the sample (which doesn't) was left alone. Always look at the result before you share it.
- The original capture is never changed; the edit is a new file.
- `annotate_capture` still works as a shorter name for the same tool.

If one operation is wrong, nothing is written:

`~json
{ "error": { "code": "INVALID_ARGUMENT", "message": "Operation 1 (rotate): degrees must be 90, 180 or 270",
  "hint": "Nothing was changed. Fix that operation and call edit_capture again.", "details": { "index": 0, "type": "rotate" } } }
`~

`~json
{ "error": { "code": "TEXT_NOT_FOUND", "message": "Operation 1: could not find \"no such words here\" in the image.",
  "hint": "Nothing was changed. Check the spelling with read_text (words: true), or give coordinates.",
  "details": { "index": 0, "text": "no such words here", "found": 0 } } }
`~

### compare_captures

`~json
{ "name": "compare_captures", "arguments": { "a": "2026-12/Snipwell AI 2026-12-14 07-22-47 window.png", "b": "invoices/invoice-marked.png", "size_mismatch": "resize_b" } }
`~

`~json
{ "identical": false, "changed_percent": 16.89,
  "changed_regions": [ { "x": 0, "y": 0, "width": 882, "height": 511, "area": 450702, "percent_of_image": 100.0 } ],
  "regions_truncated": false, "diff_capture_id": "2026-12/Snipwell AI 2026-12-14 07-22-48 diff.png" }
`~

`size_mismatch` is `error` (the default), `crop_to_overlap` or `resize_b`. Here the border made the copy larger, so the whole image counts as one changed region.

### sample_colors

Give either `points` or `palette` in one call.

`~json
{ "name": "sample_colors", "arguments": { "capture_id": "2026-12/Snipwell AI 2026-12-14 07-22-47 window.png", "points": [ { "x": 20, "y": 20 }, { "x": 300, "y": 250 } ] } }
`~

`~json
{ "colors": [ { "x": 20, "y": 20, "hex": "#E1756F" }, { "x": 300, "y": 250, "hex": "#FFFFFF" } ] }
`~

`~json
{ "name": "sample_colors", "arguments": { "capture_id": "2026-12/Snipwell AI 2026-12-14 07-22-47 window.png", "palette": 4 } }
`~

`~json
{ "palette": [ { "hex": "#FEFEFE", "percent": 87.66 }, { "hex": "#909191", "percent": 2.72 },
               { "hex": "#E4E5E4", "percent": 2.32 }, { "hex": "#CECECD", "percent": 1.52 } ] }
`~

### Library tools: search, update, export, open, delete

`~json
{ "name": "search_captures", "arguments": { "owner": "assistant", "tags": ["kc-v13"] } }
`~

`~json
{ "captures": [ { "capture_id": "2026-12/Snipwell AI 2026-12-14 07-22-47 window.png", "kind": "window",
  "tags": ["kc-v13"], "width": 882, "height": 511, "bytes": 52751, "owner": "assistant", "pinned": false } ],
  "total": 1, "offset": 0, "has_more": false }
`~

`~json
{ "name": "update_capture", "arguments": { "capture_id": "2026-12/Snipwell AI 2026-12-14 07-22-47 window.png", "rename_to": "invoice-own", "pinned": true } }
`~

`~json
{ "capture_id": "2026-12/invoice-own.png", "tags": ["kc-v13"], "pinned": true, "owner": "assistant",
  "renamed": true, "previous_capture_id": "2026-12/Snipwell AI 2026-12-14 07-22-47 window.png" }
`~

`~json
{ "name": "export", "arguments": { "capture_id": "invoices/invoice-marked.png", "format": "jpg", "quality": 80, "name": "invoice-export" } }
`~

`~json
{ "capture_id": "Exports/invoice-export.jpg", "format": "jpg", "width": 890, "height": 519, "bytes": 75397 }
`~

`~json
{ "name": "open_in_snipwell", "arguments": { "capture_id": "invoices/invoice-marked.png", "view": "editor" } }
`~

`~json
{ "capture_id": "invoices/invoice-marked.png", "view": "editor", "shown": true }
`~

`~json
{ "name": "delete_capture", "arguments": { "capture_id": "2026-12/invoice-own.png" } }
`~

`~json
{ "capture_id": "2026-12/invoice-own.png", "recycled": true, "owner": "assistant" }
`~

Who can change what:

| Capture | Rename, tag, pin | Move to the Recycle Bin |
| --- | --- | --- |
| Made by the assistant | Allowed, no prompt | Needs **Move captures an assistant made to the Recycle Bin**, then a prompt |
| Yours | Needs **Rename, tag or recycle my own captures**, then a prompt every time | Same switch, a prompt every time |

Nothing is ever deleted permanently, and nothing outside the captures folder can be touched.

### copy_to_clipboard

`~json
{ "name": "copy_to_clipboard", "arguments": { "kind": "text", "text": "Invoice 1042: total due 128.50" } }
`~

`~json
{ "kind": "text", "characters": 30, "copied": true }
`~

Snipwell asks every time, because the clipboard replaces whatever you had copied. If you click **Deny**, the assistant gets `CONSENT_DENIED` with the hint "Do not ask again unless the person asks you to."

### Resources and prompts

Clients that support MCP resources can read Snipwell's state without calling a tool:

| URI | What it returns |
| --- | --- |
| `snipwell://capabilities` | The same JSON as `get_capabilities` |
| `snipwell://captures` | The newest captures in the Library (metadata only) |
| `snipwell://capture/{capture_id}` | The capture as a PNG (the id is percent-encoded) |
| `snipwell://capture/{capture_id}/text` | The OCR text of the capture |

The `bug_report` prompt (argument: `app`) walks an assistant through: capture the app's window, read it, mark the problem, hide personal data, and draft a bug report.

### Turning single tools off

**Settings > AI assistants** has a switch for each sensitive group: **Make new files from captures**, **Open a capture in Snipwell when an assistant asks**, **Copy to my clipboard (asks every time)**, **Move captures an assistant made to the Recycle Bin (asks first)** and **Rename, tag or recycle my own captures (asks every time)**. A tool that is switched off disappears from the assistant's tool list, and a direct call returns:

`~json
{ "error": { "code": "TOOL_DISABLED", "message": "The copy_to_clipboard tool is turned off. The person at this PC can turn it on in Snipwell > Settings > AI assistants.",
  "details": { "reason": "user" } } }
`~

Administrators can set the same switches by policy (`AllowCreate`, `AllowOpenInApp`, `AllowClipboardWrite`, `AllowDeleteOwnCaptures`, `AllowModifyUserCaptures` under `HKLM\SOFTWARE\Policies\Snipwell`); then `reason` is `policy`. See the [Administrator guide](ADMIN-GUIDE.md).

### New error codes in 1.3

| Code | Meaning | What to do |
| --- | --- | --- |
| `TOOL_DISABLED` | The tool's switch is off (by you or by policy) | Ask the person to turn it on, or do without |
| `TEXT_NOT_FOUND` | `around_text` or `redact_text` found no match | Check the words with `read_text` or give coordinates |
| `CONFLICT` | An `idempotency_key` was reused with different arguments | Use a new key |
| `NOT_FOUND` | No such capture in the captures folder | Use an id from a capture tool, `list_recent_captures` or `search_captures` |
| `APP_NOT_RUNNING` | `open_in_snipwell` was called while the Snipwell app is closed | Ask the person to open Snipwell |

Every request is still written to the activity log (**Settings > AI assistants > Activity**), now with the error code, whether a prompt was shown, and how long the call took.
