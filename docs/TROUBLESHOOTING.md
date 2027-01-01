# Snipwell troubleshooting

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

Problems people have actually run into with Snipwell and its AI assistant connector, with the cause and the fix for each. Start with the decision tree, then jump to the section that matches what you see. This page covers Snipwell 1.3.19.

- [1. Quick checks](#1-quick-checks)
- [2. My assistant does not see Snipwell](#2-my-assistant-does-not-see-snipwell)
- [3. The assistant says access is off or blocked](#3-the-assistant-says-access-is-off-or-blocked)
- [4. Connect did not work](#4-connect-did-not-work)
- [5. A security rule blocks snipwell-mcp.exe](#5-a-security-rule-blocks-snipwell-mcpexe)
- [6. The capture was denied or timed out](#6-the-capture-was-denied-or-timed-out)
- [7. Window capture problems](#7-window-capture-problems)
- [8. open_in_snipwell says APP_NOT_RUNNING](#8-open_in_snipwell-says-app_not_running)
- [9. Editing, OCR and file problems](#9-editing-ocr-and-file-problems)
- [10. Limits and rate limiting](#10-limits-and-rate-limiting)
- [11. Where to look and what to send when you report a problem](#11-where-to-look-and-what-to-send-when-you-report-a-problem)

## 1. Quick checks

```mermaid
flowchart TD
    A["The assistant cannot<br/>use Snipwell"] --> B{"Does the assistant list<br/>Snipwell tools at all?"}
    B -->|"no"| C["Section 2:<br/>connection or restart"]
    B -->|"yes"| D{"What does a call return?"}
    D -->|"ACCESS_OFF"| E["Turn on the switch<br/>in Settings > AI assistants"]
    D -->|"POLICY_BLOCKED or<br/>TOOL_DISABLED by policy"| F["Your organisation's policy.<br/>Ask your administrator"]
    D -->|"TOOL_DISABLED by you"| G["Turn the tool or switch on<br/>in Settings"]
    D -->|"CONSENT_DENIED"| H["Section 6"]
    D -->|"TARGET_MINIMIZED,<br/>TARGET_NOT_FOUND"| I["Section 7"]
    D -->|"APP_NOT_RUNNING"| J["Section 8"]
    D -->|"RATE_LIMITED"| K["Section 10"]
    class A,B,D core
    class C,E,G,H,I,J,K safe
    class F warn
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

Four quick checks solve most problems:

1. In Snipwell open **Settings > AI assistants**. Is **Let AI assistants use Snipwell** on? It is off by default.
2. Does the page show your assistant as **Connected** (and later, "Connected now" while it is running)?
3. Click **View activity log**. Every request is listed, including the ones that were refused, with the reason.
4. Restart the assistant completely (for Claude Desktop, quit it from the notification area too).

## 2. My assistant does not see Snipwell

**Symptoms:** no Snipwell tools in the assistant; the assistant says it has no screenshot tool.

| Cause | Fix |
| --- | --- |
| Snipwell is not set up in the assistant | Settings > AI assistants > **Connect** (Claude Desktop, Cursor, VS Code), or **Copy config** and add it yourself. From a terminal: `snipwell-mcp.exe --status` shows which assistants are set up |
| The assistant was not restarted | Assistants read their MCP config at start. Quit Claude Desktop completely (including from the notification area) and start it again. In Cursor, restart it or open Cursor Settings > MCP and refresh. In VS Code, restart it and use Copilot Chat in Agent mode |
| The assistant cached an older tool list | Restart the assistant to see the tools added in 1.3 |
| The command is wrong | Store (MSIX) install: the command is `snipwell-mcp.exe`. Installer: the full path, normally `%LOCALAPPDATA%\Programs\Snipwell\snipwell-mcp.exe`. **Copy config** writes the right one |
| The config file has a syntax error | Fix the file. Snipwell refuses to edit a file that is not valid JSON |
| The connector cannot start | Run `snipwell-mcp.exe --version` in a terminal. If it prints a version, the program is fine. If your PC blocks it, see [section 5](#5-a-security-rule-blocks-snipwell-mcpexe) |

Note that when access is off, the assistant still sees all the tools. They just return `ACCESS_OFF`. Tools are hidden only when a specific tool or switch is off or blocked.

## 3. The assistant says access is off or blocked

| Code the assistant shows | Meaning | Fix |
| --- | --- | --- |
| `ACCESS_OFF` | The master switch is off | Turn on **Let AI assistants use Snipwell** |
| `POLICY_BLOCKED` | An administrator turned the connector off (`DisableAiAssistants`) | Contact your administrator. You cannot change this in Snipwell |
| `TOOL_DISABLED` | A tool, or the switch for its group, is off. The result's `details.reason` says `user` (you) or `policy` (administrator) | If `user`: turn on the matching switch in Settings > AI assistants (for example "Copy to my clipboard"). If `policy`: contact your administrator |

The assistant can call `get_capabilities` at any time (it works even when access is off). It lists what is on and off, and why.

## 4. Connect did not work

### "...has no settings file yet. Open Claude Desktop once ..."

**Cause:** Claude Desktop creates its settings file the first time it runs. In the Store (MSIX) build of Snipwell, Windows redirects any new file a packaged app makes inside AppData to a private copy that Claude would never see. So Snipwell refuses to create the file. (Editing an existing file is fine.)

**Fix:** open Claude Desktop once (**Settings > Developer > Edit Config** creates the file), then click **Connect** again. Or use **Copy config** and paste the snippet in yourself.

### "... is not installed for this user" / "Not installed"

Snipwell looks for the assistant's settings folder. If the folder is not there, it reports **Not installed** and creates nothing. Install and open the assistant once, or use **Copy config**.

### "The ... config file is not valid JSON" or "is not a JSON object"

Snipwell edits only the `snipwell` entry and refuses to touch a file it cannot read as plain JSON (for example, one with comments or a trailing comma). Nothing was changed. Fix the file (or remove the comments), or use **Copy config** and add Snipwell by hand.

```mermaid
flowchart TD
    A["Connect shows an error"] --> B{"What does it say?"}
    B -->|"Not installed"| C["Install and open the<br/>assistant once, or Copy config"]
    B -->|"has no settings file yet"| D["Open the assistant once<br/>(Claude Desktop: Settings,<br/>Developer, Edit Config), then Connect again"]
    B -->|"not valid JSON"| E["Fix the file, or add Snipwell<br/>by hand from Copy config"]
    B -->|"Could not write"| F["Close the assistant, check the file<br/>is not read-only, try again"]
    class A,B core
    class C,D,E,F safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

### Connected, but nothing works

**Connect never turns on the master switch.** After connecting, turn on **Let AI assistants use Snipwell** in Settings, then restart the assistant.

A backup of the file Snipwell edited is saved next to it with the extension `.bak`.

## 5. A security rule blocks snipwell-mcp.exe

**Symptom:** the assistant reports that the Snipwell server failed to start, or `snipwell-mcp.exe` is blocked when run from a terminal. On a managed PC, an attack surface reduction (ASR) rule can block unsigned programs that are not packaged. In testing this was reported with rule id C1DB55AB.

**Cause:** Snipwell releases are not code-signed at the time of writing, so a strict rule treats the unpackaged connector as an unknown program.

**Fix:** use the **Store (MSIX) package** instead of the installer. In the package, the connector is part of the app and starts through the `snipwell-mcp.exe` command alias. Do not change Defender or ASR settings, add exclusions or work around your IT controls. If you are not the administrator, ask IT to deploy the package (see the [Administrator guide](ADMIN-GUIDE.md#2-installing-installer-or-msix)).

## 6. The capture was denied or timed out

Every live capture shows a Snipwell prompt that you must answer.

| What you see | Cause | Fix |
| --- | --- | --- |
| The assistant says `CONSENT_DENIED` and you never saw a prompt | The prompt was open and unanswered for 60 seconds (the default), so it was denied automatically. **A timeout is reported with the same code as a deliberate Deny.** | Ask the assistant to try again, and answer within the time. You can raise the wait (10 to 300 seconds) with `consent_timeout_secs` in `%APPDATA%\Snipwell\mcp.json` |
| You clicked Deny, or pressed Esc | A denial is final for that request | The assistant is told not to ask again unless you ask it to |
| You cannot find the prompt | It is a topmost window titled **Snipwell** with a warning icon. Prompts queue: only one is shown at a time | Look at the taskbar and other monitors. Answer the open prompt and the next appears |
| The prompt appears every time | "Allow for this session" is hidden, or the request kind never offers it (clipboard, changing your own captures, recycling your own captures) | Turn on **Offer "Allow for this session"** in Settings, if you want it for captures. Sensitive actions always ask |
| A new assistant name appears in prompts | The name comes from the assistant itself | It is a label, not proof of identity |

```mermaid
flowchart TD
    A["CONSENT_DENIED"] --> B{"Did you see a prompt?"}
    B -->|"no"| C["It probably timed out<br/>(60 s default)"]
    C --> D["Retry and answer in time,<br/>or raise consent_timeout_secs"]
    B -->|"yes, I clicked Deny"| E["Working as designed.<br/>The assistant should not ask again"]
    B -->|"yes, but it was dismissed"| F["Closing the window or pressing Esc<br/>counts as Deny. Retry"]
    class A,B core
    class C,E warn
    class D,F safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

## 7. Window capture problems

### TARGET_MINIMIZED

**Cause:** the window is minimized. By default Snipwell refuses rather than touching your windows.

**Fix:** either restore the window yourself, or have the assistant call `capture_window` again with `restore: true`. The prompt then says "(minimized; Snipwell will restore it briefly)". After you allow it, Snipwell restores the window without switching to it, captures it, and minimizes it again. If you deny, the window is not touched.

### TARGET_NOT_FOUND

No open window matches. Window ids change when windows close, so ask the assistant to call `list_windows` again and choose a window from the fresh list. Check the app name is the program's file name (for example `Code` or `Code.exe`, not "Visual Studio Code").

### "Say which window to capture" or "Give only one of window_id, title, app or target"

`capture_window` needs exactly one selector. Blank values count as not given. This is `INVALID_ARGUMENT`.

### The image shows other windows on top of the one I wanted

The result's `method` says how it was captured. `window_content` shows only that window, even when other windows cover it. `screen` means Windows could not capture the window's own content, so Snipwell captured the rectangle on screen instead, and the result's `note` explains that covering windows may appear. Move the window to the front and capture again.

### A yellow border flashes around the window

On Windows 10 builds that lack the setting to turn off the capture border, Windows may show a yellow border for the moment of capture. Windows 11 shows none.

### "Capture the active window" captured the wrong one

`target: "active"` means the window you are working in, and Snipwell's own windows are skipped. The assistant's own window is often the one in front when it asks. Ask for a specific app or window instead.

```mermaid
flowchart TD
    A["Window capture failed<br/>or looks wrong"] --> B{"Error code?"}
    B -->|"TARGET_MINIMIZED"| C["Restore it yourself, or retry<br/>with restore: true"]
    B -->|"TARGET_NOT_FOUND"| D["list_windows again,<br/>pick from the new list"]
    B -->|"INVALID_ARGUMENT"| E["Give exactly one of window_id,<br/>title, app, target"]
    B -->|"no error but wrong image"| F{"method in the result?"}
    F -->|"screen"| G["Other windows may cover it.<br/>Bring it to the front, retry"]
    F -->|"window_content"| H["The right window was captured.<br/>Check which app or title matched"]
    class A,B,F core
    class C,D,E,G,H safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

## 8. open_in_snipwell says APP_NOT_RUNNING

**Cause:** `open_in_snipwell` (new in 1.3) writes a small request file. The Snipwell app checks for it once a second. If the app does not pick it up within 3 seconds, the connector removes the request and reports `APP_NOT_RUNNING`. That happens when:

- Snipwell is closed,
- Snipwell is busy (for example in the middle of a capture or a long operation), or
- Snipwell is only in the tray and slow to respond.

**Fix:** open Snipwell, then ask the assistant to try again. If it keeps happening with Snipwell open, check that **Open a capture in Snipwell when an assistant asks** is on in Settings (otherwise you get `TOOL_DISABLED`, not this error).

```mermaid
flowchart TD
    A["APP_NOT_RUNNING"] --> B{"Is Snipwell open?"}
    B -->|"no"| C["Open Snipwell and retry"]
    B -->|"yes, but busy or in the tray"| D["Wait a moment,<br/>bring it to the front, retry"]
    B -->|"yes, and idle"| E["Retry. If it repeats, see<br/>Where to look in section 11"]
    class A,B core
    class C,D,E safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

## 9. Editing, OCR and file problems

| Symptom | Cause | Fix |
| --- | --- | --- |
| `SANDBOX_VIOLATION` | The assistant named a file outside your Snipwell captures folder, a network or device path, or a file that is not a PNG, JPEG, GIF or BMP | Use a `capture_id` from a capture tool or `search_captures`. Assistants cannot read other folders, by design |
| `NOT_FOUND` | The capture was moved, renamed or recycled | Search again for the current id |
| `LIMIT_EXCEEDED` | A size or count limit (an image over 64 MB, more than 100 operations, over 100 points or over 100,000 clipboard characters) | Reduce the request; `details` gives the limit |
| `INVALID_ARGUMENT` in an edit | One operation is invalid. The message names it ("Operation 3 (box): ..."). **Nothing was changed** | Fix that operation and send the edit again |
| `TEXT_NOT_FOUND` in an edit | An `around_text` phrase was not found by OCR | Check the spelling, use fewer words (several words must be on one line, in order), or give coordinates |
| `REDACTION_NOT_FOUND` | `redact_text` with `require_match` found nothing | Check the text or category, or look at the capture with `read_text` |
| `OCR_UNAVAILABLE` | Windows text recognition failed, or the language is not installed | Use a language from `features.ocr_languages` in `get_capabilities`, or install the Windows language pack |
| Text added by an edit looks blocky | Edits draw text with a built-in 5x7 pixel font. This is a known limit of 1.3 | Use `callout` or `label` for short phrases; for polished text use the Snipwell editor (open the capture with `open_in_snipwell`) |
| Redaction missed something | OCR cannot read every font, size or contrast | Check the result. Use `redact` with a rectangle for important areas |
| Test shots are in `Pictures\Snipwell\<year-month>` | Captures assistants make are saved to your Library (tagged `ai-assistant`) | Delete them in the Library, or turn off **Save assistant captures to the Library** |
| A capture file is "missing" after `delete_capture` | It is in the Recycle Bin | Restore it from the Recycle Bin |
| A rename in the Library is refused | The new name is a reserved Windows name, such as CON, PRN, AUX, NUL, COM1–COM9 or LPT1–LPT9 | Choose another name |
| An image does not open | From 1.3.18, images are decoded only up to 64 megapixels | Resize or crop the image in another app, then open the smaller copy |
| An assistant's request to open a capture does nothing | From 1.3.18, the image must be inside the captures folder, and requests older than 60 seconds are ignored | Move the image into the captures folder and send a new request |
| Text is still readable under a blur | Blur below 100% can leave text readable | Select the region and click **Use solid fill** |
| A copied capture is not in Win+V history | **Keep captures in clipboard history** is off | Turn it on in **Settings**; earlier copies are not added back |

## 10. Limits and rate limiting

`RATE_LIMITED` means a per-minute limit was reached. The result's `retry_after_ms` says how long to wait. Defaults: 60 calls and 12 captures per minute, plus 30 edits, 20 exports, 10 deletes, 6 clipboard copies and 6 open requests. The captures-per-minute limit can be changed (1 to 60) with the slider in Settings. The full list is in [SECURITY.md](SECURITY.md#6-rate-limits).

If an assistant keeps hitting the limit, it is probably in a retry loop. Use the activity log to see what it is doing.

## 11. Where to look and what to send when you report a problem

| Where | What it shows |
| --- | --- |
| Settings > AI assistants > **View activity log** | Every request, newest first, with the outcome and code |
| `%LOCALAPPDATA%\Snipwell\mcp-audit.log` | The same, as a file (JSON lines) |
| Tray icon menu (while an assistant is connected) | Revoke "allow for this session", open the log, disconnect the assistant |
| `snipwell-mcp.exe --version` | The connector's version |
| `snipwell-mcp.exe --status` | Which assistants are set up, and where their config files are |
| `get_capabilities` (from the assistant) | What is on, off or blocked, and the limits |
| `%LOCALAPPDATA%\Snipwell\logs` | Technical logs of the app |
| `SNIPWELL_MCP_LOG` environment variable | Set it (for example to `debug`) in the assistant's config so the connector writes more to its standard error. Where that output goes depends on the assistant |

When you open an issue on GitHub, please include: the Snipwell version (**About**), Windows version, installer or Store package, the assistant and its version, the error code, and the matching lines from the activity log. Remove anything private first. Never post screenshots or capture files that contain private information. See also [FAQ.md](FAQ.md) and [SECURITY.md](SECURITY.md#15-reporting-a-vulnerability).
