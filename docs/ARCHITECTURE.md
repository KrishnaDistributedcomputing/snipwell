# Snipwell architecture

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

This page explains how Snipwell is put together: the desktop app, the local connector that AI assistants talk to, and how a request travels from an assistant to your screen and back. It describes Snipwell 1.3.18 (the current release). Items marked **New in 1.3** were added in that release.

- [1. The big picture](#1-the-big-picture)
- [2. Components](#2-components)
- [3. How a request flows](#3-how-a-request-flows)
- [4. Inside the connector](#4-inside-the-connector)
- [5. Edit pipeline (new in 1.3)](#5-edit-pipeline-new-in-13)
- [6. Library, ownership and the Recycle Bin (new in 1.3)](#6-library-ownership-and-the-recycle-bin-new-in-13)
- [7. Opening a capture in the app (new in 1.3)](#7-opening-a-capture-in-the-app-new-in-13)
- [8. Connecting an assistant (1.2)](#8-connecting-an-assistant-12)
- [9. Packaging: one MSIX, two entries](#9-packaging-one-msix-two-entries)
- [10. Files on disk](#10-files-on-disk)
- [11. Design decisions](#11-design-decisions)

## 1. The big picture

Snipwell has two programs that work together but run separately:

- **Snipwell.exe** is the app you use: capture, editor, Library, Settings.
- **snipwell-mcp.exe** is the connector. It has no window of its own. An AI assistant (Claude Desktop, Cursor, VS Code, Claude Code or another local MCP client) starts it and talks to it over standard input and output (stdio).

There is no network in this picture. The connector opens no port and makes no network call.

```mermaid
flowchart LR
    A["AI assistant<br/>(MCP client)"] <-->|"stdio only<br/>JSON-RPC"| M["snipwell-mcp.exe<br/>(connector)"]
    M --> G["Safety layer<br/>switch, policy, limits, consent"]
    G --> C["Snipwell core<br/>capture, OCR, edit"]
    C --> S[("Screen and<br/>windows")]
    C --> L[("Captures folder<br/>(sandbox)")]
    M --> U[("Audit log")]
    P["Snipwell.exe<br/>(Settings and Library)"] -. "mcp.json,<br/>open request file" .- M
    class A ext
    class M,C,P core
    class G safe
    class S,L,U warn
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

## 2. Components

| Component | What it is | Where it lives |
| --- | --- | --- |
| **Snipwell shell** | The WinUI 3 app (C#, .NET 8) that you see: Capture, Editor, Library, Settings. | `ui/Snipwell`, built as `Snipwell.exe` |
| **Core library** | The Rust code that does the real work: capture, OCR, recording, Library index, paths and settings. Built as `snipwell_core.dll` and called by the shell through a small C interface. | `src/` (crate `snipwell`, library `snipwell_core`) |
| **MCP connector** | The Rust program assistants launch. Built on the Rust MCP SDK (`rmcp` 3.13) with only the stdio transport compiled in. | `crates/snipwell-mcp`, built as `snipwell-mcp.exe` |
| **MSIX connector entry** | A second, hidden application entry in the Store package so the connector can run as a console program with its own command-line alias. | `packaging/msix/AppxManifest.xml` |
| **Open-request file** | A small file the connector writes so the running app shows a capture. | `%LOCALAPPDATA%\Snipwell\mcp-open-request.json` |

Only the Group Policy key `Policies\Flick`, the ADMX file names and older `.flick.json` tag files keep an earlier name, for compatibility.

```mermaid
flowchart TB
    subgraph APP["Snipwell.exe (WinUI 3 shell)"]
        UI["Capture, Editor,<br/>Library, Settings"]
    end
    subgraph CORE["snipwell_core.dll (Rust core)"]
        CAP["Capture and OCR"]
        LIB["Library index"]
        PTH["Paths and settings"]
    end
    subgraph MCP["snipwell-mcp.exe (connector)"]
        SRV["MCP server<br/>tools, resources, prompts"]
        SAFE["Consent, policy,<br/>sandbox, limits, audit"]
        BE["Windows backend"]
    end
    UI -->|"C interface"| CORE
    SRV --> SAFE --> BE
    BE -->|"links the same code"| CORE
    class UI core
    class CAP,LIB,PTH core
    class SRV,BE core
    class SAFE safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

### Why the connector links the core instead of calling the app

The connector uses the same Rust core as the app (the `Backend` trait has a Windows implementation that wraps it). Three reasons:

1. **It works when Snipwell is closed.** An assistant starts the connector on demand. If the connector needed the app to be running, the feature would fail in the most common case.
2. **No extra attack surface.** A named pipe or local port would be reachable by other programs. Everything stays inside one process that the assistant started.
3. **Same behaviour.** Capture, OCR, folders and the Library index are the same functions the app uses, so files end up in the same places.

The cost is that the app and the connector are separate processes. They share a few small files (section 10) instead of talking directly. The Library page shows new assistant captures the next time it refreshes.

In tests, the protocol, safety and edit logic run against a fake backend, so they are tested on any operating system. The Windows backend (window capture, OCR, registry, clipboard, Recycle Bin, tray, consent dialog) needs a Windows PC.

## 3. How a request flows

This is what happens when an assistant asks for a window capture.

```mermaid
sequenceDiagram
    autonumber
    participant AI as AI assistant
    participant MCP as snipwell-mcp
    participant You as You (consent prompt)
    participant OS as Windows
    AI->>MCP: capture_window (app: chrome)
    MCP->>MCP: Check switch, policy, tool list, rate limit
    MCP->>You: "Claude wants to capture the window ..."
    You-->>MCP: Allow once
    MCP->>OS: Capture that window's own pixels
    OS-->>MCP: Image
    MCP->>MCP: Save to captures folder, write audit line
    MCP-->>AI: JSON result plus PNG image
```

Every tool call starts the same way (`Snipwell.begin` in the source): read the person's settings and Group Policy again, check that the tool is allowed, then apply the rate limits. Only after that does the tool ask for consent and do its work. Because settings are re-read on every call, turning access off in Settings or by policy takes effect on the very next request.

## 4. Inside the connector

```mermaid
flowchart TD
    R["Request from the assistant"] --> I{"idempotency_key<br/>seen before?"}
    I -->|"yes, same arguments"| RP["Replay the first result<br/>(no prompt, no new file)"]
    I -->|"no"| B["Begin: settings, policy,<br/>tool status, rate limits"]
    B -->|"refused"| E["Error result with a stable code<br/>(audited)"]
    B -->|"ok"| P{"Needs consent?"}
    P -->|"yes"| D["Consent prompt"]
    D -->|"denied or timed out"| E
    D -->|"allowed"| W["Do the work"]
    P -->|"no"| W
    W --> O["Result: JSON and optional PNG<br/>(audit line written)"]
    class R,I,B,P,D,W core
    class RP,O safe
    class E bad
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

The main source files in `crates/snipwell-mcp/src`:

| File | Job |
| --- | --- |
| `server.rs` | The v1.1 and v1.2 tools, the shared "begin" checks, consent and idempotency handling |
| `agent.rs` | The v1.3 tools: capabilities, edit, compare, colours, search, update, delete, export, open, clipboard |
| `edit.rs`, `font5x7.rs` | The 21 edit operations and the built-in 5x7 pixel font |
| `compare.rs`, `ocrtext.rs` | Image comparison, palette, OCR word boxes, phrase and category search |
| `resources.rs` | MCP resources and prompts |
| `policy.rs`, `settings.rs` | Tool groups, switches, Group Policy values and the `mcp.json` settings |
| `consent.rs` | What each prompt says and which requests may be "allowed for the session" |
| `sandbox.rs` | The rules for which files an assistant may touch |
| `ratelimit.rs`, `idempotency.rs` | Per-minute limits, retry keys |
| `audit.rs`, `sessions.rs` | The activity log and the "connected now" status files |
| `errors.rs`, `schemas.rs` | Stable error codes and output schemas |
| `select.rs` | Choosing a window for `capture_window` |
| `clientconfig.rs` | One-click Connect and Disconnect for assistant config files |
| `library.rs` | Saving files, names, tags, ownership and sidecars |
| `win/` | Windows backend: window capture, registry, Recycle Bin, clipboard, tray, consent dialog |

## 5. Edit pipeline (new in 1.3)

`edit_capture` never changes the source image. It reads it, applies the operations in memory in order, and saves a new file only if every operation worked.

```mermaid
flowchart LR
    S["Source capture<br/>(read only)"] --> V{"Validate all<br/>operations"}
    V -->|"any invalid"| X["Error, nothing written"]
    V -->|"all valid"| T["Resolve around_text<br/>boxes with OCR"]
    T --> Q["Apply operations<br/>in order, in memory"]
    Q --> Z{"save is false?"}
    Z -->|"yes"| PV["Preview only"]
    Z -->|"no"| N["New file in captures folder,<br/>tagged ai-assistant"]
    N --> R["Result: new capture_id<br/>and PNG preview"]
    PV --> R
    class S,V,T,Q,Z core
    class N,R,PV safe
    class X bad
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

Limits: 1 to 100 operations per call, 2000 points per freehand stroke, 500 characters per text, and results up to 16384 pixels on the longest side and about 16.7 million pixels in total (64 MB of image data). After a crop, resize, rotate or border, later operations use the new size. Text is drawn with a built-in 5x7 pixel font, so it is plain and blocky (see [Known gaps](#known-gaps)).

**Editor in 1.3.18.** The Editor toolbar groups tools into Edit, Annotate, View and File, with one zoom readout. **Save project** writes a separate `.kcap` file beside the original capture and never overwrites the original. A project keeps the original image; Copy, Save copy and Print flatten the marks into the output.

## 6. Library, ownership and the Recycle Bin (new in 1.3)

Every file an assistant makes carries the auto tag `ai-assistant`, written by Snipwell. A tool argument can never add or remove it. That tag decides what the assistant may do later.

```mermaid
flowchart TD
    C["Assistant asks to change<br/>or recycle a capture"] --> O{"Whose file is it?"}
    O -->|"made by the assistant"| A1["Tag, rename, pin:<br/>no prompt"]
    O -->|"made by the assistant"| A2["Recycle: needs the<br/>'recycle captures I made' switch,<br/>then a prompt"]
    O -->|"made by you"| Y1["Tag, rename, pin or recycle:<br/>needs the 'change my captures' switch,<br/>then a prompt every time"]
    A2 --> RB["Windows Recycle Bin<br/>(you can restore it)"]
    Y1 --> RB
    A2 -.->|"switch off"| RF["Refused: TOOL_DISABLED"]
    Y1 -.->|"switch off"| RF
    class C,O,A1 core
    class A2,Y1 warn
    class RB safe
    class RF bad
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

- Deletes go to the **Windows Recycle Bin** (through the shell's "allow undo" delete). There is no permanent delete tool. The capture's sidecar file (`.kcap.json`) goes with it.
- Renames and tag changes also move or update the sidecar and the Library index entry. Library rename refuses reserved Windows names: CON, PRN, AUX, NUL, COM1–COM9 and LPT1–LPT9. Choose another name. Library writes stay inside the Library folder, even through folder links.
- New files get unique names: " (2)", " (3)" and so on are added instead of overwriting.

## 7. Opening a capture in the app (new in 1.3)

`open_in_snipwell` does not send a window message or any input. The connector writes a request file. The running app checks for that file once a second, deletes it, and shows the capture.

```mermaid
sequenceDiagram
    participant AI as AI assistant
    participant MCP as snipwell-mcp
    participant F as mcp-open-request.json
    participant APP as Snipwell.exe
    AI->>MCP: open_in_snipwell (capture_id)
    MCP->>F: Write request (path, view)
    loop every 1 second
        APP->>F: Look for the file
    end
    APP->>F: Read and delete
    APP->>APP: Show the capture (editor or library)
    MCP->>F: File gone? (checked every 0.1 s)
    MCP-->>AI: shown: true
    Note over MCP,F: If the file is still there after 3 seconds,<br/>the connector removes it and returns APP_NOT_RUNNING
```

The app only opens files with the extensions `png`, `jpg`, `jpeg`, `bmp` or `gif`, and only if the file exists.

**From 1.3.18**, an open request opens only an image inside the captures folder, and requests older than 60 seconds are ignored. Images above 64 megapixels are not decoded. Helper programs (FFmpeg, Notepad and File Explorer) start by their full paths.

## 8. Connecting an assistant (1.2)

Settings > AI assistants has Connect and Disconnect buttons for Claude Desktop, Cursor and VS Code. They run `snipwell-mcp.exe --connect` or `--disconnect`, which edits only the `snipwell` entry in that assistant's MCP config file.

```mermaid
flowchart TD
    A["Connect clicked"] --> F{"Client folder<br/>exists?"}
    F -->|"no"| NI["Not installed:<br/>nothing is created"]
    F -->|"yes"| X{"Packaged (MSIX) build and<br/>config file missing?"}
    X -->|"yes"| M1["Refuse: open the assistant once,<br/>or use Copy config"]
    X -->|"no"| J{"File is valid JSON<br/>with an object server list?"}
    J -->|"no"| M2["Refuse: file left untouched"]
    J -->|"yes"| BK["Copy to .bak"]
    BK --> WR["Add or update only<br/>the snipwell entry"]
    WR --> OK["Connected.<br/>The AI assistants switch<br/>is not turned on."]
    class A,F,X,J,BK,WR core
    class OK safe
    class NI,M1,M2 warn
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

Connecting never turns on **Let AI assistants use Snipwell**. That switch stays off until you turn it on.

## 9. Packaging: one MSIX, two entries

The Store package (MSIX) contains two application entries:

- **Snipwell** (`Snipwell.exe`), the visible app with a start-up task.
- **SnipwellMcp** (`snipwell-mcp.exe`), hidden from the Start menu (`AppListEntry="none"`), allowed to run several copies at once (`SupportsMultipleInstances`), with a console execution alias named `snipwell-mcp.exe`.

The alias puts `snipwell-mcp.exe` on the PATH so an assistant can start it with working stdin and stdout. The installer build (`Snipwell-Setup-1.3.18.exe`) installs the same files to `%LOCALAPPDATA%\Programs\Snipwell` without needing the alias; assistants use the full path instead.

```mermaid
flowchart LR
    subgraph PKG["Snipwell.msix"]
        A1["Application: Snipwell<br/>Snipwell.exe"]
        A2["Application: SnipwellMcp<br/>hidden, multi-instance<br/>snipwell-mcp.exe"]
    end
    A2 --> AL["Alias on PATH:<br/>snipwell-mcp.exe"]
    AL --> AS["AI assistant starts it"]
    class A1,A2 core
    class AL,AS ext
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

## 10. Files on disk

| File | Written by | Purpose |
| --- | --- | --- |
| `%APPDATA%\Snipwell\mcp.json` | Settings page | The person's AI assistant switches and limits |
| `%LOCALAPPDATA%\Snipwell\mcp-audit.log` | Connector | Activity log (JSON lines), rotated at 5 MB to `mcp-audit.log.1` |
| `%LOCALAPPDATA%\Snipwell\mcp-sessions\<pid>.json` | Connector | Live "connected now" status for Settings; removed on exit |
| `%LOCALAPPDATA%\Snipwell\mcp-idempotency.json` | Connector | Retry keys and their results (kept 1 hour) |
| `%LOCALAPPDATA%\Snipwell\mcp-open-request.json` | Connector, then app deletes | Request to show a capture |
| `<capture>.kcap.json` | Connector and app | Sidecar: tags, auto tags, pinned |
| Captures folder (default `Pictures\Snipwell`) | App and connector | Images. Assistant files go to `YYYY-MM\Snipwell AI <date time> <kind>.png` |

```mermaid
flowchart LR
    APP["Snipwell.exe"] -->|"writes"| ST["mcp.json<br/>(%APPDATA%)"]
    ST -->|"read on every call"| MCP["snipwell-mcp.exe"]
    subgraph LOCAL["%LOCALAPPDATA%\Snipwell"]
        direction TB
        F1["mcp-audit.log"]
        F2["mcp-sessions"]
        F3["mcp-idempotency.json"]
        F4["mcp-open-request.json"]
    end
    MCP -->|"writes"| LOCAL
    APP -->|"reads, and deletes<br/>the open request"| LOCAL
    MCP --> CF[("Captures folder<br/>and sidecars")]
    APP --> CF
    class APP,MCP core
    class ST,F1,F2,F3,F4,CF warn
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

## 11. Design decisions

- **Local only.** Snipwell decided on 13 December 2026 that no network transport will be added to the product. The connector speaks MCP over stdio to assistants on the same PC. HTTP, SSE, WebSocket, TCP or loopback listeners and any cloud relay are out of scope. Local assistants, including ones backed by local models, connect by starting `snipwell-mcp.exe` themselves.
- **Observe, never control.** The connector never clicks, types, scrolls or controls other apps. A build test enforces this (see [SECURITY.md](SECURITY.md#10-the-input-injection-ban-and-the-build-time-scan)).
- **Settings re-read on every call.** Turning something off takes effect immediately.
- **Everything an assistant can act on is a structured result.** Refusals are normal tool results with a stable error code, not protocol errors.

## Known gaps

- Recording and scrolling capture for assistants are planned for 1.4. The assistant tools do not record video or scroll.
- Text added by `edit_capture` uses a basic built-in 5x7 pixel font.
- A consent prompt that times out is reported as `CONSENT_DENIED` (the code `CONSENT_TIMEOUT` exists but is not produced yet).
- `open_in_snipwell` can report `APP_NOT_RUNNING` when the app is busy or minimised to the tray and does not pick up the file within 3 seconds.
- There is no on-disk text search index and no regular-expression search in 1.3.
