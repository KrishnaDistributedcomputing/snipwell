# Snipwell frequently asked questions

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

Short answers about Snipwell and its AI assistant connector. They describe Snipwell 1.3.19. For detail, follow the links.

- [The basics](#the-basics)
- [Privacy and safety](#privacy-and-safety)
- [Using it with an assistant](#using-it-with-an-assistant)
- [Captures, editing and files](#captures-editing-and-files)
- [Administrators](#administrators)
- [Versions and plans](#versions-and-plans)

## The basics

### What is Snipwell?

Snipwell is a free, offline screen capture and screen recording app for Windows 10 and 11 by Krishna Venkataraman. You can capture a region, window or full screen, mark it up in the editor, run on-device OCR and record the screen. Its key feature is a **local connector for AI assistants**, so that tools such as Claude Desktop, Cursor, VS Code and Claude Code can see your screen, with your permission. The tagline: *The screenshot tool your AI assistant can safely use.*

### What is MCP?

The Model Context Protocol is the standard way AI assistants plug into local tools. Snipwell's connector, `snipwell-mcp.exe`, is an MCP server that speaks over standard input and output.

### Which assistants work?

Any assistant that can start a local MCP server over stdio. Snipwell has one-click **Connect** for Claude Desktop, Cursor and VS Code, and **Copy config** for everything else, including Claude Code and assistants backed by local models. See [EXAMPLES.md](EXAMPLES.md#3-setting-up-a-client).

### Is it free? Does it need an account?

Yes, Snipwell is free, and no, it does not need an account. There is no sign-in or licence check in the app.

### How is Snipwell related to Krishna Capture and Flick?

They are earlier names of the same app. The product was called Krishna Capture before 1.1.0. For compatibility, the Group Policy key `Policies\Flick`, the `Flick.admx` template files and older `.flick.json` tag files keep that name, and Snipwell still reads them.

## Privacy and safety

### Does Snipwell send my screenshots anywhere?

No. Snipwell makes no network connections for its features, has no telemetry and no account. See [PRIVACY.md](../PRIVACY.md). The only exit for data is the reply to an assistant you connected and approved. After that, the assistant's own privacy terms apply.

```mermaid
flowchart LR
    S["Your screen"] --> C["Snipwell connector<br/>(on your PC)"]
    C -->|"only after you click Allow"| A["The assistant you connected"]
    C -.-x N["The internet:<br/>no connection from Snipwell"]
    A --> V["That assistant's own<br/>privacy terms apply"]
    class S,C core
    class A warn
    class N,V ext
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

*Diagram summary:* Your screen content goes through the Snipwell connector on your PC and reaches the assistant you connected only after you click Allow; Snipwell itself does not connect to the internet, and the assistant's own privacy terms apply to anything it receives.

### Can an assistant capture my screen without asking?

No. It is off by default, and every live capture shows a Snipwell prompt. If you choose **Allow for this session**, further captures of that kind (full screen, an area, or one app's windows) do not ask again until the assistant disconnects. You can hide that choice in Settings so that every capture asks.

### Can an assistant click, type or control my PC through Snipwell?

No. Snipwell only looks. It cannot click, type, scroll, move the mouse, or open and close programs. An automated test fails the build if the connector uses those kinds of Windows interfaces. See [SECURITY.md](SECURITY.md#10-the-input-injection-ban-and-the-build-time-scan).

### What can an assistant read on my PC?

Only images (PNG, JPEG, GIF, BMP up to 64 MB) inside your Snipwell captures folder, and what you approve it to capture live. It cannot read other folders, documents or your clipboard.

### Can an assistant delete my files?

Only if you turn on the matching switch (off by default), only one file at a time, only after a prompt, and only into the **Recycle Bin**. There is no permanent delete.

### Can an assistant change my clipboard?

Only if you turn on **Copy to my clipboard** (off by default), and then it asks every single time. It can never read the clipboard.

### What if a web page tries to trick my assistant into capturing my screen?

You will see a Snipwell prompt that says what is being captured and which assistant is asking. If you did not ask for it, click Deny. Snipwell also labels text from your screen as untrusted, but the prompt is the real protection. See the example in [SECURITY.md](SECURITY.md#2-threat-model).

### Is there a record of what assistants did?

Yes. **Settings > AI assistants > View activity log** lists every request, including refused ones. It is a local file and contains no images or recognised text.

### How do I turn all of it off?

Turn off **Let AI assistants use Snipwell** (the default), or click **Disconnect** for an assistant. Your administrator can switch it off for everyone with policy.

### Are my copied screenshots synced to other devices?

Every image, text and colour copy from Snipwell is marked with Windows clipboard flags (`CanUploadToCloudClipboard` = 0) so Windows won't sync it to your other devices. **Settings > Keep captures in clipboard history** is on by default, so you can paste earlier copies with **Win+V** on this PC. Turn it off to exclude new copies from clipboard history as well, using `CanIncludeInClipboardHistory` = 0 and `ExcludeClipboardContentFromMonitorProcessing`.

## Using it with an assistant

### How do I set it up?

1. Install Snipwell. 2. Settings > AI assistants > **Connect** next to your assistant. 3. Turn on **Let AI assistants use Snipwell**. 4. Restart the assistant. Connecting does not turn on the switch by itself. Step by step: [GUIDE.md](GUIDE.md).

### What can I ask?

Things like "capture my Chrome window and tell me why this page is broken", "box the error and blur the customer names", "what changed between these two screenshots?" and "make a how-to guide for this task". See [EXAMPLES.md](EXAMPLES.md#1-things-you-can-ask-your-assistant).

### Why does the assistant say I have to restart it?

Assistants read their tool list when they start. After connecting, or after upgrading to a version with new tools (1.3 adds many), restart the assistant.

### An assistant said CONSENT_DENIED but I never saw a prompt. Why?

The prompt waited 60 seconds without an answer and was denied. Timeouts use the same code as a deliberate Deny. Ask again and answer in time. See [TROUBLESHOOTING.md](TROUBLESHOOTING.md#6-the-capture-was-denied-or-timed-out).

### Why can't it capture my minimized window?

By default Snipwell will not touch your windows. The assistant can ask again with `restore: true`; if you allow it, Snipwell restores the window without switching to it, captures it, and minimizes it again. See [TROUBLESHOOTING.md](TROUBLESHOOTING.md#7-window-capture-problems).

### Does the window capture include windows that cover it?

Not any more. Since 1.2, Snipwell captures the window's own content with the Windows capture interface, so covering windows are not in the image. If that is unavailable, it falls back to the on-screen area and says so in the result.

### Claude Desktop says my config file does not exist.

Claude creates it on first use. Open Claude Desktop once (Settings > Developer > Edit Config), then Connect again. The reason is explained in [TROUBLESHOOTING.md](TROUBLESHOOTING.md#4-connect-did-not-work).

### My PC blocks snipwell-mcp.exe.

Use the Store (MSIX) package instead of the installer. Don't change antivirus or attack surface reduction settings. See [TROUBLESHOOTING.md](TROUBLESHOOTING.md#5-a-security-rule-blocks-snipwell-mcpexe).

### Can several assistants connect at once?

Yes. Each assistant starts its own connector process, with its own connection, session permissions and rate-limit counters. Settings shows each one under "Connected now". Prompts are shown one at a time.

### Does Snipwell need to be open?

Not for capturing, reading, editing, searching or exporting: the connector works by itself. It does need to be open for `open_in_snipwell`, which shows a capture in the app.

## Captures, editing and files

### Where do captures go?

Into your Snipwell captures folder (by default `Pictures\Snipwell`). Captures an assistant makes are in a `YYYY-MM` subfolder, named like `Snipwell AI 2026-12-14 09-15-42 window.png`, and carry an automatic `ai-assistant` tag in the Library.

### Does an assistant change my original screenshot when it marks it up?

No. Editing always makes a **new file**. The original is never modified, and all of an edit's operations are applied together or not at all.

### Can an assistant blur or hide private information before sharing?

Yes. `edit_capture` has `redact` (a solid cover for an area) and `redact_text` (find text with OCR and cover it, or find all emails, card numbers, phone numbers, keys or URLs), plus blur and pixelate. Use `redact` or `redact_text` rather than blur for secrets. OCR can miss text, so look at the result before you share it.

### Why does text added by the assistant look blocky?

Edits draw text with a basic built-in 5x7 pixel font. That is a known limit of 1.3. Open the capture in the Snipwell editor (`open_in_snipwell`) for nicer text.

### Can an assistant search the text inside my screenshots?

Not as a search. `search_captures` looks at file names, tags, kind, app, date and owner. To find text inside one image, the assistant uses `read_text` with `find`. There is no text index yet.

### Can an assistant record my screen or capture a scrolling page?

Not in 1.3. Recording for assistants and passive scroll capture are planned for 1.4. The plan: off by default, one window, 60 seconds at most, no audio, and a prompt every time. Snipwell will never scroll or send input for you.

### What is the .kcap.json file next to my captures?

A small sidecar with tags, automatic tags and the pinned state. It is moved with the capture and goes to the Recycle Bin with it. Older versions used `.flick.json`, which Snipwell can still read. An editable project is a separate `.kcap` file.

### How do I hide private text in a capture before sharing it?

In the Editor, choose **Blur** (**B**) and drag over the text, then click **Use solid fill** or set the strength to 100%. Blur below 100% can leave text readable. At 100% the region is a solid fill with square corners. Then copy, save a copy or print the image.

### Does saving a project change my original capture?

No. **Save project** (in the File group, or the **...** menu when the window is narrow) never overwrites the original capture. It writes a separate editable `.kcap` file beside it, holding the original image and the annotations. The `.kcap` file is Snipwell's editable project format and is different from the `.kcap.json` tag file. If the project contains a blurred area, Snipwell warns **This project still holds the original image**: choose **Export image** (the default) for a flattened image to share, **Save project** to keep the editable project, or **Cancel** to write nothing. The question is asked once per session for each project.

### Can I print a capture?

Yes. Press **Ctrl+P** in the Editor or click **Print**, or right-click an image in the Library or Recent captures and choose **Print…**. Recordings can't be printed. See [Copy, save and export](GUIDE.md#5-copy-save-and-export).

### Does Snipwell have offline voice commands?

Yes. Snipwell has offline voice commands, which are off by default; turn them on under **Settings > Voice commands**. They use the Windows speech recognizer with a fixed list of phrases. Say "Hey Krishna" followed by a command, or hold **Ctrl+Shift+Space** while you speak, for example "capture region", "start recording" or "undo". Audio is never stored or sent anywhere.

## Administrators

### Can I block it across the company?

Yes. Set `DisableAiAssistants` = 1 in `HKLM\SOFTWARE\Policies\Snipwell` (or `Policies\Flick`). See the [Administrator guide](ADMIN-GUIDE.md).

### Can I allow only some tools?

Yes. `AllowedTools` (a short allow list) or `DisabledTools` (a block list), plus a switch for each group of sensitive actions. See [ADMIN-GUIDE.md](ADMIN-GUIDE.md#6-turning-tools-off-one-by-one).

### Which registry key should I use, Snipwell or Flick?

The connector reads every AI assistant policy value from both, machine before user, Snipwell before Flick, first found wins (and `DisableAiAssistants` = 1 anywhere wins). The ADMX template writes `DisableAiAssistants` under Flick and the 1.3 values under Snipwell. Details: [ADMIN-GUIDE.md](ADMIN-GUIDE.md#3-registry-policies).

### Where is the audit log and can I collect it?

`%LOCALAPPDATA%\Snipwell\mcp-audit.log` on each PC, JSON lines, rotated at 5 MB. Collect it with any file forwarder. See [ADMIN-GUIDE.md](ADMIN-GUIDE.md#7-collecting-the-audit-log).

### Is Snipwell code-signed?

Not yet, at the time of writing. On PCs that block unsigned programs, use the Store (MSIX) package.

## Versions and plans

### What is new in 1.3?

The full agentic toolkit: 10 new tools (`get_capabilities`, `edit_capture`, `compare_captures`, `sample_colors`, `search_captures`, `update_capture`, `delete_capture`, `export`, `open_in_snipwell`, `copy_to_clipboard`), a richer `read_text`, structured results with stable error codes, retry keys, resources and prompts, new Settings switches and new Group Policy values. See [../CHANGELOG.md](../CHANGELOG.md).

### What is the current version?

Snipwell 1.3.19, released on 31 December 2026. It rewrites the in-app Help with question-style answers, updates the welcome tour and refreshes the documentation. It includes the updates from 1.3.14 to 1.3.18: Print, the file location menu, blur strength and styles, clipboard privacy, and a colour-grouped Editor toolbar, with Save project keeping the original capture. See the [1.3.19 release](https://github.com/KrishnaDistributedcomputing/snipwell/releases/tag/v1.3.19). Microsoft Store updates roll out gradually; the GitHub release page always has the latest installer.

### What is the UI spec sheet?

UI spec sheet is a feature added in Snipwell 1.3.12 that reads a capture on your PC and writes a design spec: colours, WCAG contrast checks, estimated text sizes and layout. Open it with the **UI spec sheet** button in the Editor's File group (or the **...** menu), or right-click a capture in Recent captures or the Library and choose **UI spec sheet...**. You can save it as Markdown, design tokens (JSON), Figma tokens or an AI handoff prompt. Nothing is uploaded.

### What is planned?

1.4: recording and passive scroll capture for assistants, with strict consent. Snipwell will stay local-only (no network transport) and will never control the PC.

### How do I report a bug or a security problem?

Bugs: a GitHub issue, with the details listed in [TROUBLESHOOTING.md](TROUBLESHOOTING.md#11-where-to-look-and-what-to-send-when-you-report-a-problem). Security: see [SECURITY.md](SECURITY.md#15-reporting-a-vulnerability).
