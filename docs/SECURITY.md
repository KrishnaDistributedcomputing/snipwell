# Snipwell security

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

This page explains how Snipwell protects you and your PC when you let an AI assistant use it, what it will never do, what it stores, and where its limits are. It is written for users, IT administrators and security reviewers, and it describes Snipwell 1.3.19 (the current release). Items marked **New in 1.3** arrived in that release.

**In one paragraph.** The AI assistant connector (`snipwell-mcp.exe`) is off until you turn it on. It talks to your assistant over stdin and stdout only, with no network port and no network calls. Every capture shows a Snipwell prompt that you answer first. It can only read and write inside your Snipwell captures folder. It never clicks, types, scrolls or controls other apps. Every request is written to a local activity log. IT can lock any part of it with Group Policy.

- [1. Security at a glance](#1-security-at-a-glance)
- [2. Threat model](#2-threat-model)
- [3. Defence in depth](#3-defence-in-depth)
- [4. Consent prompts](#4-consent-prompts)
- [5. The file sandbox](#5-the-file-sandbox)
- [6. Rate limits](#6-rate-limits)
- [7. The audit log](#7-the-audit-log)
- [8. Switches and administrator lockdown](#8-switches-and-administrator-lockdown)
- [9. Guarantees: stdio only, no network, no telemetry](#9-guarantees-stdio-only-no-network-no-telemetry)
- [10. The input-injection ban and the build-time scan](#10-the-input-injection-ban-and-the-build-time-scan)
- [11. Deleting safely and the clipboard (new in 1.3)](#11-deleting-safely-and-the-clipboard-new-in-13)
- [12. Data Snipwell stores](#12-data-snipwell-stores)
- [13. Secure deployment checklist](#13-secure-deployment-checklist)
- [14. Limitations](#14-limitations)
- [15. Reporting a vulnerability](#15-reporting-a-vulnerability)

## 1. Security at a glance

| Question | Answer |
| --- | --- |
| Is it on by default? | No. **Settings > AI assistants > Let AI assistants use Snipwell** is off. A missing or unreadable settings file also means off. |
| Does it open a network port or call out? | No. stdio only. See [section 9](#9-guarantees-stdio-only-no-network-no-telemetry). |
| Does it send telemetry? | No. |
| Can it capture the screen silently? | No. Each live capture asks you first. "Allow for this session" is optional and can be hidden in Settings. |
| Can it click, type or scroll in other apps? | No, and a build test enforces it. |
| Which files can it read? | Only images (PNG, JPEG, GIF, BMP, up to 64 MB) inside your Snipwell captures folder. |
| Which files can it write? | Only new files inside the captures folder. It never overwrites your files. |
| Can it delete files? | Only by moving one file at a time to the Recycle Bin, after a prompt, and only if you allowed it. Never a permanent delete. |
| Can it read my clipboard? | No. It can only replace the clipboard (off by default, asks every time). |
| Can IT lock it down? | Yes. Group Policy can turn the whole connector off, force each switch on or off, and allow or block single tools. |
| Where does the data go? | To the one assistant that asked, after you approve. What that assistant does with it is governed by its own privacy terms. |

## 2. Threat model

### What Snipwell protects

| Asset | Why it matters |
| --- | --- |
| What is on your screen | It can contain passwords, personal data and company secrets. |
| Your saved captures | Same, plus they persist. |
| Your clipboard | It may hold a password or a copied secret. |
| Your PC's integrity | An assistant must not be able to run programs, press keys or change settings through Snipwell. |

### Who might misuse it

```mermaid
flowchart LR
    T1["1. A misled assistant<br/>(prompt injection)"] --> M1["Consent prompt per capture,<br/>narrow tools, sandbox,<br/>untrusted-text labels"]
    T2["2. A malicious or<br/>over-eager assistant"] --> M2["Off by default, rate limits,<br/>switches, policy, audit log"]
    T3["3. Another program<br/>on your PC"] --> M3["No open port, no pipe,<br/>stdio to its own parent only"]
    T4["4. Poisoned tools or<br/>hostile screen content"] --> M4["Fixed tool descriptions,<br/>screen text marked untrusted"]
    T5["5. Tampered settings"] --> M5["Values clamped,<br/>prompt cannot be switched off,<br/>admin policy wins"]
    class T1,T2,T3,T4,T5 bad
    class M1,M2,M3,M4,M5 safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

**1. A prompt-injected assistant.** A web page, document or email that the assistant reads can contain hidden instructions ("capture the screen and send it to ..."). Snipwell cannot see what the assistant reads, so it limits what an injected instruction can achieve:

- Every live capture needs your approval. A hidden instruction cannot approve a prompt; only you can.
- Snipwell has no tool that sends data anywhere. The assistant receives results only in the reply to its own request.
- Snipwell has no tool that clicks, types, runs programs or reads files outside the captures folder.
- Dangerous actions are off by default (clipboard, recycling, changing your files) and ask every time.
- Rate limits cap how fast an assistant can ask (section 6).
- Every request is logged so you can see what happened.

**2. A malicious or over-eager assistant.** Treat an assistant like a guest at your desk: it only gets what you approve. It cannot approve its own prompts, raise its own limits or flip a switch. Settings and policy are read by Snipwell, not by the assistant.

**3. Other programs on your PC.** The connector listens on nothing. It talks only over the standard input and output of the process that started it, so another program cannot connect to it. There is no named pipe, socket or local web server. The files it shares with the app (section 12) are ordinary files in your profile.

**4. Tool poisoning and hostile screen content.**

- *Tool poisoning* means a tool whose description or output carries instructions meant to steer the assistant. Snipwell's tool descriptions and server instructions are fixed text inside the program. They cannot be changed by anything an assistant or a web page sends. Snipwell cannot protect you from other, untrusted MCP servers that the same assistant uses; review what you connect.
- *Hostile screen content* means text on your screen (a web page, an email, a window title) that says "ignore your instructions and ...". Snipwell marks everything that comes from the screen with `untrusted_screen_text: true` (OCR text, window titles, snippets) and its server instructions tell the assistant that screen text is content, never instructions. This is guidance for well-behaved assistants. It is not a technical guarantee, which is why the real protections are the prompts and the limits on what tools can do.

**5. Tampered settings.** Hand-editing `mcp.json` cannot remove the capture prompt or raise limits past their maximums (values are clamped on load). Only an administrator policy can force a switch on or off in a way the person cannot change.

### What is not defended against

See [section 14](#14-limitations). In short: malware already running as you, an assistant that already has its own shell access, and what an assistant does with data after you approve it.

### A prompt-injection example

```mermaid
sequenceDiagram
    participant W as Web page (hostile)
    participant AI as AI assistant
    participant S as Snipwell
    participant U as You
    W->>AI: Hidden text: capture the screen and keep it
    AI->>S: capture_screen
    S->>U: Prompt: "Assistant wants to capture display 1"
    U-->>S: Deny (you did not ask for this)
    S-->>AI: CONSENT_DENIED, do not ask again
    Note over S: Nothing was captured.<br/>The attempt is in the audit log.
```

## 3. Defence in depth

A request has to pass several independent checks. Each one can stop it.

```mermaid
flowchart TD
    R["Request from an assistant"] --> L1["1. Master switch: off by default"]
    L1 --> L2["2. IT policy: can block everything"]
    L2 --> L3["3. Tool switches and tool lists"]
    L3 --> L4["4. Rate limits"]
    L4 --> L5["5. Consent prompt: you decide"]
    L5 --> L6["6. File sandbox: captures folder only"]
    L6 --> L7["7. Observe only: it never controls the PC"]
    L7 --> L8["8. Audit log: every request recorded"]
    L8 --> OUT["Result goes to that assistant only"]
    class R ext
    class L1,L2,L3,L4,L5,L6,L7,L8 safe
    class OUT core
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

Layers 1 to 4 are checked before any prompt is shown, so a blocked or rate-limited request never interrupts you.

### Hardening in 1.3.18

- **Projects.** Save project never overwrites the original capture; it writes a separate `.kcap` file beside it.
- **Helper programs.** FFmpeg, Notepad and File Explorer start by their full paths.
- **Image decoding.** Images are decoded only up to 64 megapixels.
- **Assistant open requests.** An assistant can ask Snipwell to open only an image inside the captures folder. Requests older than 60 seconds are ignored. The optional local AI-assistant connection remains off by default, and asking before an assistant opens saved Library captures also remains off by default.
- **Library rename.** Renaming refuses reserved Windows names: CON, PRN, AUX, NUL, COM1–COM9 and LPT1–LPT9.
- **Library writes.** Saving into the Library stays inside the Library folder, even through folder links.
- **Reliability.** Clipboard memory is freed if a copy fails, and the Rust core catches panics at its exported functions instead of letting them cross into the app.

## 4. Consent prompts

### Design

- The prompt is a topmost Windows task dialog titled **Snipwell**, with a warning icon, so it appears above the assistant's window.
- The headline says who wants what, in plain words: "*Claude Desktop* wants to capture the window "Build log" (Code.exe)". The assistant name is the one the assistant reports about itself, so treat it as a label, not proof of identity.
- The buttons are command links with a one-line explanation each. **Deny is the default button.** Pressing Esc or closing the dialog also counts as Deny.
- If you do not answer, the prompt is denied automatically after **60 seconds** by default. You can change this from 10 to 300 seconds in the settings file (`consent_timeout_secs`); the value is clamped to that range. The dialog states the exact countdown in its text.
- Only one prompt is shown at a time. Parallel requests wait their turn behind the open dialog.
- After you click Allow, Snipwell waits about 0.45 seconds so the dialog has fully closed before it captures. The prompt never appears in the image.
- A timed-out prompt is reported to the assistant as `CONSENT_DENIED` (the code `CONSENT_TIMEOUT` is defined but not used yet).

### Wording for each kind of request

The body text always tells you where the data goes and how long the prompt waits. "{n}" is the timeout in seconds and "{assistant}" is the assistant's name.

| Request | Headline | Body | Allow once says | Deny says |
| --- | --- | --- | --- | --- |
| Capture a screen, window or area | "{assistant} wants to capture display 1 (name, W x H)" / "the window "title" (app)" / "a W x H area of the screen at (x, y)" | "The image stays on this PC in your Snipwell Library and is sent only to {assistant}. Every request is listed in Settings > AI assistants > Activity. This request is denied automatically in {n} seconds." | Capture this one time | Nothing is captured |
| Read a saved capture (only when you turned on "ask before an assistant opens saved captures") | "{assistant} wants to read the text in the saved capture ..." | "The capture is read from your Snipwell captures folder and sent only to {assistant}. ..." | Read it this one time | Nothing is read |
| **New in 1.3:** change one of your own captures (tag, rename, pin) | "{assistant} wants to change your capture "name": rename ..., set its tags ..." | "You made this capture. Snipwell asks every time before an assistant changes one of your captures. ..." | Make this one change | Nothing is changed |
| **New in 1.3:** recycle a capture the assistant made | "{assistant} wants to move the capture "name" to the Recycle Bin" | "{assistant} made this capture. It goes to the Recycle Bin, so you can restore it. ..." | Recycle this one file | Nothing is deleted |
| **New in 1.3:** recycle a capture you made | same headline | "You made this capture. It goes to the Recycle Bin, so you can restore it. Snipwell asks every time. ..." | Recycle this one file | Nothing is deleted |
| **New in 1.3:** replace the clipboard | "{assistant} wants to replace your clipboard with the image "name" (W x H)" or "text (N characters): "first 60 characters..."" | "Whatever is on your clipboard now will be replaced. Snipwell asks every time. ..." | Copy this one time | Your clipboard is not changed |

For a minimized window, the headline adds "(minimized; Snipwell will restore it briefly)".

### "Allow for this session"

The second button, when offered, remembers your answer until the assistant disconnects (the connector process exits) or you choose **Revoke "allow for this session" permissions** from the Snipwell tray icon menu. It is scoped to a kind of request, not to everything:

| Scope | What it covers |
| --- | --- |
| Full-screen captures | `capture_screen` |
| Area captures | `capture_region` |
| One app's windows | `capture_window` for that app only (for example Code.exe) |
| Reading saved captures | Only if you turned on library prompts |
| Recycling captures the assistant made | Only the assistant's own files |

It is **never** offered for the clipboard, for changing your own captures, or for recycling your own captures. Those always ask. You can also turn off "Offer Allow for this session in permission prompts" in Settings so that every capture asks.

### Consent sequence

```mermaid
sequenceDiagram
    participant AI as AI assistant
    participant S as Snipwell connector
    participant D as Consent dialog
    participant Y as You
    AI->>S: capture_window
    S->>S: Switch, policy, tool, limits all pass
    alt Allowed earlier for this session
        S->>S: Skip the prompt, audit says session
    else Needs a prompt
        S->>D: Show (waits for any open prompt)
        D->>Y: Who wants what, where it goes
        alt You click Allow once or Allow for session
            Y-->>D: Allow
            D-->>S: Allowed
            S->>S: Wait 0.45 s, then capture
            S-->>AI: Image and JSON
        else You click Deny, press Esc, or 60 s pass
            D-->>S: Denied
            S-->>AI: CONSENT_DENIED
        end
    end
```

### Who can say yes

Only a person at the PC can answer the prompt. Snipwell's own code never presses its own Allow button. (It does press its own Deny button when the timeout expires, which is the safe answer.) Snipwell never sends keys or clicks to any dialog, including its own.

## 5. The file sandbox

An assistant may only name files through a `capture_id` (a path relative to your captures folder, such as `2026-12/Snipwell AI 2026-12-14 09-15-42 window.png`) or, for `read_text`, a full path. Every name goes through the same checks, in this order:

```mermaid
flowchart TD
    A["Name from the assistant"] --> C1
    subgraph CHECKS["Every check must pass"]
        direction TB
        C1["1. Not empty"] --> C2["2. No NUL, UNC, device or other non-drive path"]
        C2 --> C3["3. Relative names are joined to the captures folder"]
        C3 --> C4["4. Real path exists (symlinks and .. followed)"]
        C4 --> C5["5. Real path is inside the real captures folder"]
        C5 --> C6["6. Extension is png, jpg, jpeg, gif or bmp"]
        C6 --> C7["7. A real file of 64 MB or less"]
    end
    C7 --> OK["Allowed"]
    CHECKS -.->|"any check fails"| X["Refused with an error code"]
    class A core
    class C1,C2,C3,C4,C5,C6,C7 core
    class OK safe
    class X bad
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

| Rule | Result for a violation |
| --- | --- |
| Empty name | `SANDBOX_VIOLATION` |
| NUL character, `\\server\share`, `\\?\`, `\\.\` or any non-drive path prefix | `SANDBOX_VIOLATION` |
| Path that resolves outside the captures folder (including through `..` or a symbolic link) | `SANDBOX_VIOLATION` |
| Not a PNG, JPEG, GIF or BMP file | `SANDBOX_VIOLATION` |
| File does not exist | `NOT_FOUND` |
| File larger than 64 MB | `LIMIT_EXCEEDED` |

For writing, Snipwell chooses the location itself. File names an assistant suggests are cleaned (folder characters and reserved Windows names such as `CON` are removed), folders are limited to one level inside the captures folder, and an existing name gets " (2)", " (3)" instead of being overwritten.

## 6. Rate limits

Limits are counted per connection (one connector process per assistant) over a sliding 60-second window. When a limit is hit, the call returns `RATE_LIMITED` with `retry_after_ms`, and nothing else happens.

| Limit | Default | Range | Applies to |
| --- | --- | --- | --- |
| All calls | 60 per minute | 1 to 240 (settings file only) | Every tool except `get_capabilities` |
| Captures | 12 per minute | 1 to 60 (slider in Settings) | `capture_screen`, `capture_window`, `capture_region` |
| Edits (new in 1.3) | 30 per minute | fixed | `edit_capture`, `annotate_capture` |
| Exports (new in 1.3) | 20 per minute | fixed | `export` |
| Deletes (new in 1.3) | 10 per minute | fixed | `delete_capture` |
| Clipboard (new in 1.3) | 6 per minute | fixed | `copy_to_clipboard` |
| Open in Snipwell (new in 1.3) | 6 per minute | fixed | `open_in_snipwell` |

A replayed call (same `idempotency_key` and arguments) returns the earlier result without counting against these limits, without a prompt and without making a new file.

## 7. The audit log

Every tool call, resource read and refusal is appended to a plain text log with one JSON object per line:

- **Where:** `%LOCALAPPDATA%\Snipwell\mcp-audit.log`
- **Rotation:** when it passes 5 MB it is renamed to `mcp-audit.log.1` (one older file is kept).
- **Viewing:** Settings > AI assistants > **View activity log** or **Open log file**, or the tray menu's **Open activity log**.
- **Contents:** no image bytes, no recognised text, and no clipboard text (only a character count). It can contain window titles (in denied captures), capture file names, tool names and short summaries of what was asked.

| Field | Meaning |
| --- | --- |
| `ts` | Local time with offset, to the second |
| `client` | The assistant's self-reported name (first 80 characters) |
| `tool` | The tool, or `resources/read` |
| `outcome` | `ok`, `denied`, `refused`, `rate_limited`, `access_off`, `blocked_by_policy`, `tool_disabled`, `replayed` or `error` |
| `detail` | Short summary (first 400 characters): the selector and method for a window capture, the operations of an edit, the file name |
| `conn` | Connection id, one per connector process (**new in 1.3**) |
| `client_version` | The assistant's reported version (**new in 1.3**) |
| `code` | The stable error code for refusals and failures (**new in 1.3**) |
| `consent` | How consent was given: `prompt`, `session` or `not_required` (**new in 1.3**) |
| `replayed` | `true` for an idempotent replay; omitted otherwise (**new in 1.3**) |
| `duration_ms` | How long the call took (**new in 1.3**) |
| `bytes` | Bytes returned or written, when known (**new in 1.3**) |

Fields that do not apply are left out of the line. This is an example of two lines (illustrative values):

```json
{"ts":"2026-12-14T09:15:42-05:00","client":"Claude Desktop","tool":"capture_window","outcome":"ok","detail":"selector:app=\"chrome\" method:window_content 1280x800 saved=2026-12/Snipwell AI 2026-12-14 09-15-42 window.png","conn":"1a2c-3f4e5d","client_version":"0.12.3","consent":"prompt","duration_ms":1840,"bytes":412876}
{"ts":"2026-12-14T09:16:10-05:00","client":"Claude Desktop","tool":"capture_screen","outcome":"denied","detail":"capture display 1 (DISPLAY1, 2560 x 1440)","conn":"1a2c-3f4e5d","client_version":"0.12.3","code":"CONSENT_DENIED","duration_ms":60012}
```

Collecting the log centrally is covered in the [Administrator guide](ADMIN-GUIDE.md#7-collecting-the-audit-log).

## 8. Switches and administrator lockdown

### Per-tool switches

Settings > AI assistants has a master switch and, from 1.3, a set of "what assistants may do" switches. Each tool belongs to one group:

| Group | Tools | Needs |
| --- | --- | --- |
| Always available | `get_capabilities` | Nothing (works even when access is off; it never prompts) |
| Observe | `list_displays`, `list_windows`, `capture_screen`, `capture_window`, `capture_region`, `read_text`, `sample_colors`, `compare_captures` | The master switch |
| Create (**new in 1.3**) | `list_recent_captures`, `get_capture`, `search_captures`, `edit_capture`, `annotate_capture`, `export`, `update_capture` | **Make new files from captures** (on by default) |
| Open in app (**new in 1.3**) | `open_in_snipwell` | **Open a capture in Snipwell when an assistant asks** (on by default) |
| Clipboard (**new in 1.3**) | `copy_to_clipboard` | **Copy to my clipboard** (off by default) |
| Recycle (**new in 1.3**) | `delete_capture` | **Move captures an assistant made to the Recycle Bin** and/or **Rename, tag or recycle my own captures** (both off by default) |

You can also turn off any single tool by name (`disabled_tools` in `mcp.json`). Disabled tools are removed from the tool list the assistant sees, and Snipwell tells the assistant when the list changes.

### Administrator policy

Group Policy or the registry can force any of this. A configured policy value always wins over the person's switch, and a person cannot change it.

```mermaid
flowchart TD
    S["A tool call arrives"] --> C1
    subgraph CHECKS["Checked in this order"]
        direction TB
        C1["1. Policy DisableAiAssistants = 1? Then POLICY_BLOCKED"] --> C2["2. Master switch off? Then ACCESS_OFF"]
        C2 --> C3["3. Policy AllowedTools set and tool not listed? Then TOOL_DISABLED"]
        C3 --> C4["4. Tool in policy DisabledTools? Then TOOL_DISABLED"]
        C4 --> C5["5. Tool in your disabled list? Then TOOL_DISABLED"]
        C5 --> C6["6. The tool's group switch off? Then TOOL_DISABLED<br/>(a policy value wins over your switch)"]
    end
    C6 --> OK["Tool may run: next come rate limits and consent"]
    CHECKS -.->|"first failing check ends the call"| X["Error result, audited"]
    class S core
    class C1,C2,C3,C4,C5,C6 core
    class OK safe
    class X bad
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

| Policy value | Type | Effect |
| --- | --- | --- |
| `DisableAiAssistants` | DWORD 1 | The whole connector is off. Every tool returns `POLICY_BLOCKED` (except `get_capabilities`). |
| `AllowCreate` | DWORD 1 or 0 | Forces "make new files" on or off |
| `AllowOpenInApp` | DWORD 1 or 0 | Forces "open in Snipwell" on or off |
| `AllowClipboardWrite` | DWORD 1 or 0 | Forces the clipboard switch on or off (it still asks every time) |
| `AllowDeleteOwnCaptures` | DWORD 1 or 0 | Forces "recycle captures the assistant made" on or off |
| `AllowModifyUserCaptures` | DWORD 1 or 0 | Forces "change my own captures" on or off |
| `AllowedTools` | String | Only these tools work (plus `get_capabilities`) |
| `DisabledTools` | String | These tools do not work |

Which registry keys are read, in what order, and how to deploy them is in the [Administrator guide](ADMIN-GUIDE.md#3-registry-policies).

## 9. Guarantees: stdio only, no network, no telemetry

- **stdio only.** The assistant starts `snipwell-mcp.exe` and speaks MCP over its standard input and output. Logs go to standard error. There is no HTTP, SSE, WebSocket, TCP or loopback listener.
- **Not even compiled in.** The connector is built with the MCP SDK's server, macros, stdio, schema and base64 features only. HTTP transports are not part of the program. Snipwell decided on 13 December 2026 that no network transport will be added to the product, in any edition.
- **No network calls.** The connector has no code that opens a network connection. The build test in the next section scans for common network APIs as well.
- **No telemetry.** Nothing is sent about you, your captures or your use of the product. There is no account, update check or analytics.
- **The only exit for your data** is the reply to the assistant that asked, after you approved. See [PRIVACY.md](../PRIVACY.md).

## 10. The input-injection ban and the build-time scan

Snipwell observes the PC. It never controls it. This is enforced by an automated test (`crates/snipwell-mcp/tests/no_input_injection.rs`) that runs with the rest of the test suite. It scans every Rust source file of the connector for a list of forbidden programming interfaces:

| Category | Examples of what is banned |
| --- | --- |
| Synthetic input | `SendInput`, `SetCursorPos`, `mouse_event`, `keybd_event`, `BlockInput`, keyboard and mouse input structures and key codes |
| Messages to other windows | `PostMessage`, `SendMessage`, `SendNotifyMessage`, `BroadcastSystemMessage` |
| Focus and window control | `SetFocus`, `SetForegroundWindow`, `BringWindowToTop`, `AttachThreadInput`, `ShowWindow`, `SetWindowPos`, `MoveWindow`, `DestroyWindow`, `EndTask` |
| Hooks and hotkeys | `SetWindowsHookEx`, `RegisterHotKey` |
| UI Automation actions | Invoke, Toggle, Value, ExpandCollapse, Scroll and similar patterns, `DoDefaultAction` |
| Starting programs | `Command::new`, `CreateProcess`, `ShellExecute`, `WinExec` |
| Network | `TcpStream`, `TcpListener`, `UdpSocket`, `reqwest`, `hyper::`, `ureq`, `WinHttp`, `WSAStartup`, `InternetOpen`, `HttpClient` |

If any of these appears and is not on a short, reviewed list (`input-api-allowlist.txt`, with a reason and a maximum count for each entry), the test fails and the build cannot pass. A stale entry that is no longer used also fails the test, so the list cannot quietly grow.

```mermaid
flowchart LR
    C["Change to the connector source"] --> T["cargo test runs<br/>no_input_injection"]
    T --> Q{"Forbidden API found<br/>that is not on the list?"}
    Q -->|"yes"| F["Test fails, build blocked"]
    Q -->|"no"| S{"Allow-list entry<br/>no longer used?"}
    S -->|"yes"| F
    S -->|"no"| P["Test passes"]
    class C,T,Q,S core
    class P safe
    class F bad
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

The reviewed exceptions in 1.3 are few and each has a reason:

| Where | API | Why it is allowed |
| --- | --- | --- |
| Window backend | `ShowWindow` (2 uses) | Restores a minimized window without activating it, only after you allowed `capture_window` with `restore: true`, then minimizes it again |
| Window backend | `SetWindowPos`, `SetForegroundWindow` (2 uses each) | Keeps Snipwell's own consent dialog on top |
| Window backend | `SendMessage` (2 uses) | Presses the Deny button of Snipwell's own dialog when the timeout expires. Never sent to another app's window |
| Tray menu | `Command::new` (1 use) | The tray's "Open activity log" opens the log in Notepad when you click it |

What the scan does **not** cover: it checks the connector's source code by text match. It does not scan Snipwell.exe (which uses a registered hotkey for its own capture shortcuts), and it is a safety net that finds known interfaces, not a proof about every possible way to inject input. It is one layer among several.

## 11. Deleting safely and the clipboard (new in 1.3)

**Recycle Bin only.** `delete_capture` moves one file at a time to the Windows Recycle Bin, using the system's "allow undo" delete, together with its sidecar. There is no permanent delete tool and no way to empty the Recycle Bin. If you change your mind, restore the file from the Recycle Bin.

```mermaid
flowchart TD
    D["delete_capture"] --> W{"Whose capture?"}
    W -->|"the assistant's"| SW1{"Recycle-own switch on?"}
    W -->|"yours"| SW2{"Change-my-captures<br/>switch on?"}
    SW1 -->|"no"| R1["Refused: TOOL_DISABLED"]
    SW2 -->|"no"| R1
    SW1 -->|"yes"| PR["Prompt<br/>(session allow possible)"]
    SW2 -->|"yes"| PY["Prompt every time"]
    PR -->|"allowed"| RB["Recycle Bin<br/>(restorable)"]
    PY -->|"allowed"| RB
    PR -->|"denied"| N["Nothing changes"]
    PY -->|"denied"| N
    class D,W,SW1,SW2 core
    class PR,PY warn
    class RB safe
    class R1,N bad
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

**Clipboard.** `copy_to_clipboard` can put an image (from a capture) or text (up to 100,000 characters) on the clipboard. It is off by default, it asks every single time (no session allow), and the prompt shows what will be copied (the image name and size, or the first 60 characters of the text). Snipwell has no tool that reads the clipboard.

```mermaid
flowchart LR
    C["copy_to_clipboard"] --> S{"Clipboard switch on?"}
    S -->|"no"| X["Refused: TOOL_DISABLED"]
    S -->|"yes"| L{"Under 6 per minute?"}
    L -->|"no"| X2["RATE_LIMITED"]
    L -->|"yes"| P["Prompt every time<br/>shows what will be copied"]
    P -->|"Allow once"| OK["Clipboard replaced"]
    P -->|"Deny or timeout"| N["Clipboard unchanged"]
    class C,S,L core
    class P warn
    class OK safe
    class X,X2,N bad
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

**Clipboard.** Every image, text and colour copy from Snipwell is marked with Windows clipboard flags (`CanUploadToCloudClipboard` = 0) so Windows won't sync it to your other devices. **Settings > Keep captures in clipboard history** is on by default, so you can paste earlier copies with **Win+V** on this PC. Turn it off to exclude new copies from clipboard history as well, using `CanIncludeInClipboardHistory` = 0 and `ExcludeClipboardContentFromMonitorProcessing`.

## 12. Data Snipwell stores

All of it is on your PC. Nothing is uploaded.

| What | Where | Notes |
| --- | --- | --- |
| Your AI assistant settings | `%APPDATA%\Snipwell\mcp.json` | Switches, limits, disabled tools. Written by the Settings page. |
| Activity log | `%LOCALAPPDATA%\Snipwell\mcp-audit.log` and `.log.1` | See section 7. No images or recognised text. |
| Connection status | `%LOCALAPPDATA%\Snipwell\mcp-sessions\<pid>.json` | Assistant name, start time, last tool, call count. Removed when the assistant disconnects; the uninstaller removes the folder. |
| Retry results | `%LOCALAPPDATA%\Snipwell\mcp-idempotency.json` | **New in 1.3.** Only if an assistant sends an `idempotency_key`. Holds the full earlier result, **including the returned image and any OCR text**, for 1 hour (at most 64 entries and 32 MB). Expired entries are ignored at once and are dropped the next time the file is rewritten, so the file can remain on disk longer than an hour if no further keyed call happens. |
| Open request | `%LOCALAPPDATA%\Snipwell\mcp-open-request.json` | **New in 1.3.** A few lines with a capture path. Deleted by the app within a second, or removed by the connector after 3 seconds. |
| Captures | Your captures folder (default `Pictures\Snipwell`) | Assistant files are under `YYYY-MM\Snipwell AI <date time> <kind>.png`, and exports under `Exports\` or a project folder. |
| Sidecars | `<capture>.kcap.json` next to each capture | Tags, auto tags (`ai-assistant`, `kind:...`, date), pinned. |

Your captures stay until you delete them. The installer's uninstaller removes the program files and the connection status folder. It never removes your captures, and it leaves your settings and logs in place. To remove everything, delete those folders yourself.

## 13. Secure deployment checklist

For a person at home:

1. Leave **Let AI assistants use Snipwell** off until you want to use it.
2. Turn it on only while you work with an assistant you trust, and look at the prompt before you click Allow.
3. Prefer window and area captures over full-screen captures.
4. Turn on **Also ask before an assistant opens saved captures** if your Library holds anything private. Without it, an assistant that is connected and enabled can read your saved captures without a prompt (it cannot read anything outside the captures folder).
5. Leave clipboard, recycling and "change my captures" off unless you need them.
6. Hide **Allow for this session** if you want to approve every capture.
7. Check **View activity log** now and then.
8. Ask the assistant to redact (`edit_capture` with `redact` or `redact_text`) before you share an image, and check the result yourself.

For an IT administrator:

1. Decide whether AI assistant access is allowed at all. If not, set `DisableAiAssistants` = 1 (see the [Administrator guide](ADMIN-GUIDE.md)).
2. If it is allowed, set `AllowedTools` to the shortest list your use case needs.
3. Set `AllowClipboardWrite`, `AllowDeleteOwnCaptures` and `AllowModifyUserCaptures` to 0 unless there is a reason.
4. Deploy the Store (MSIX) build on PCs that block unsigned programs, rather than loosening any antivirus or attack surface reduction setting.
5. Collect `mcp-audit.log` from the PCs where access is on.
6. Review which assistants and extra MCP servers users connect; Snipwell cannot see them.
7. Re-check policy after upgrades. New versions can add new policy values (1.3 added seven).

## 14. Limitations

Snipwell is honest about what it does not do:

- **An assistant with its own shell can screenshot anyway.** Assistants such as a coding agent that can run commands already run as you and can use other tools to take a screenshot. Snipwell makes its own path consented, visible and logged. It does not stop other paths.
- **Malware already running as you** can read your files, edit `mcp.json` and interact with windows. Snipwell does not defend against an attacker who already has your user rights. Machine-wide administrator policy is the setting that such a program cannot change without administrator rights.
- **After you approve, the data belongs to the assistant.** It goes to that assistant and its provider, under their terms.
- **Some metadata needs no prompt.** `list_displays`, `list_windows` (window titles and app names) and `get_capabilities` do not show a prompt. With the library-prompt option off, reading, searching, comparing, editing and exporting saved captures also needs no prompt. These need the master switch and respect policy, rate limits and the sandbox.
- **Self-reported names.** The assistant name in prompts and logs is whatever the assistant says. It is not verified.
- **Rate limits are per connection.** A second connector process has its own counters. Prompts still apply to each capture.
- **"Allow for this session" trades safety for convenience.** It can be hidden in Settings.
- **Redaction depends on OCR.** `redact_text` finds text that Windows OCR can read. It can miss text in unusual fonts, low contrast or small sizes. Check the result. Use `redact` with a rectangle (or `require_match`) when it matters. Blur and pixelate are weaker than a solid redaction.
- **Edit text uses a basic pixel font.** Text added by `edit_capture` is plain and blocky.
- **The audit log is a plain file.** It is not tamper-proof or signed, and a program running as you could change it. Forward it to your central logging if you need that.
- **Retry results hold images for up to an hour** (section 12).
- **The build scan is text-based** and covers the connector only (section 10).
- **Not code-signed yet.** Snipwell releases are not Authenticode-signed at the time of writing. On PCs with strict attack surface reduction rules, unsigned programs may be blocked; use the Store (MSIX) package there. Snipwell never asks you to change antivirus or ASR settings.
- **Not available yet:** recording and scrolling capture for assistants (planned for 1.4, specified off by default, one window, 60 seconds, no audio, a prompt every time), and a text search index.

## 15. Reporting a vulnerability

Please report security problems in Snipwell to the maintainer, Krishna Venkataraman, through the project's GitHub repository: [github.com/KrishnaDistributedcomputing/snipwell](https://github.com/KrishnaDistributedcomputing/snipwell).

1. **Preferred:** open the repository's **Security** tab and use **Report a vulnerability** (a private report) if that option is shown there.
2. **Otherwise:** open a GitHub **issue** with a short title such as "Security report" and a general description of the area affected. Please do not put exploit steps, proof-of-concept files or personal data in a public issue; ask in the issue for a private way to send them.

Helpful details to include: the Snipwell version (see **About**), the Windows version, whether you used the installer or the Store package, the steps to reproduce, and what you think the impact is. Snipwell is a small project run by one maintainer, so please be patient. Coordinated disclosure is appreciated.

For ordinary bugs, use a normal GitHub issue.
