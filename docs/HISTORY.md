# A short history of screen capture, and why agents need a safer way to see your screen

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

From a key that printed the screen on paper to AI assistants that ask for screenshots: how screen capture tools changed, what changed when AI agents started looking at screens, and why capture for agents needs consent, limits and a record.

Snipwell is a screen capture app for Windows by Krishna Venkataraman. It is not affiliated with, endorsed by or connected to any of the other products named on this page. They are mentioned only as part of the history.

- [1. Timeline](#1-timeline)
- [2. The keyboard era: printing the screen](#2-the-keyboard-era-printing-the-screen)
- [3. Dedicated capture tools and editors](#3-dedicated-capture-tools-and-editors)
- [4. Snipping comes to Windows](#4-snipping-comes-to-windows)
- [5. Open-source tools and sharing by link](#5-open-source-tools-and-sharing-by-link)
- [6. Text, long pages and video](#6-text-long-pages-and-video)
- [7. The agentic shift](#7-the-agentic-shift)
- [8. Why it matters: consented, limited, auditable capture](#8-why-it-matters-consented-limited-auditable-capture)
- [9. How the job changed](#9-how-the-job-changed)
- [10. Examples with an AI assistant](#10-examples-with-an-ai-assistant)
- [Sources](#sources)

## 1. Timeline

```mermaid
timeline
    title Screen capture through the years
    1981 : Print Screen key on the original IBM PC keyboard
    1985 : Early Mac screenshot shortcuts, Command-Shift-3 and Command-Shift-4
    1990 : Snagit, an early third-party capture tool
    2002 : Snipping Tool as a PowerToy for the Tablet PC
    2007 : Vista includes Snipping Tool, Greenshot, ShareX roots (ZScreen), Jing and Gyazo
    2012 : ZScreen and ZUploader become ShareX
    2018 : Snip and Sketch with Win+Shift+S, macOS Mojave screenshot toolbar
    2021 : Snip and Sketch renamed Snipping Tool in Windows 11
    2023 : Snipping Tool text actions and screen recording
    2024 : Windows Recall privacy debate, Claude computer use, Model Context Protocol
    2025 : OpenAI Operator, MCP tool poisoning research
    2026 : Snipwell adds a local MCP connector for AI assistants
```

## 2. The keyboard era: printing the screen

**Print Screen.** The original IBM PC keyboard, introduced in 1981, already had a **PrtSc** key. Under MS-DOS, Print Screen copied the text on the screen to the printer port, so the screen really was printed. In graphical operating systems the key's job changed: it saved a picture of the screen to the clipboard instead. In Windows, Print Screen captures the whole screen and Alt+Print Screen captures the active window. Since Windows 8, Win+Print Screen saves the capture to your Pictures folder.

**The Mac.** Early Mac keyboards had no function keys, and Command-Shift plus a number stood in for them. An Apple technical note from March 1985 describes Command-Shift-3, which saved a screenshot to disk, and Command-Shift-4, which sent one to the printer. Those two shortcuts are still the Mac's main screenshot keys. In 2018, macOS Mojave added Command-Shift-5, which opens a toolbar with options for capturing, recording and choosing where to save.

In this era, the person at the keyboard took every capture, and a capture was just a copy of pixels.

## 3. Dedicated capture tools and editors

Pressing Print Screen only got you pixels on the clipboard. Third-party tools added the rest: choosing a region or window, annotating the capture, and saving or sending it.

- **Snagit** (TechSmith) was first launched in 1990. It replaced the built-in Print Screen function and added features on top of it. Its workflow is organised as capture, edit and share, and it later added text recognition and panoramic (scrolling) capture.
- **Skitch** appeared in 2007 as a Mac tool for snapping, marking up and sharing images.
- Other commercial capture and annotation tools followed over the years, aimed at testers, support teams, trainers and writers of documentation.

The pattern was set: capture, mark up, share. For most of the next two decades, capture tools competed on how well they did those three steps.

## 4. Snipping comes to Windows

**Tablet PC, 2002.** Microsoft's Snipping Tool started as a PowerToy for the Tablet PC, included in the Experience Pack for Windows XP Tablet PC Edition. Before release it was called "Snippet". One design goal was to show what a stylus could do, especially free-form capture that wasn't limited to rectangles. Bill Gates demonstrated free-form capture at the Tablet PC launch on November 7, 2002.

**Windows Vista, 2007.** From Vista on, Snipping Tool was part of Windows itself, not only the Tablet PC edition. It could capture a window, a rectangle, a free-form area or the whole screen, and you could mark up the result with a pen and a highlighter.

**Snip & Sketch, 2018.** Windows 10 version 1809 added a newer app, first called Screen Sketch and then Snip & Sketch, along with the **Win+Shift+S** shortcut that opens the snipping overlay. The older Snipping Tool showed a notice that it was being retired, but it stayed in Windows 10.

**Windows 11, 2021.** In August 2021, a Windows 11 Insider build renamed Snip & Sketch to **Snipping Tool** and removed the old Snipping Tool. Later updates added shapes (2024), text actions such as copying and redacting recognised text (2023), screen recording (first in 2023 for Insiders), and an **Ask Copilot** option on a capture (2025). From 2023, pressing Print Screen in Windows 11 opens Snipping Tool by default.

## 5. Open-source tools and sharing by link

**Open source.**
- **Greenshot**, first released in 2007, is a free, open-source screenshot tool for Windows. It is aimed at project managers, testers and developers, and has region, window and full-screen capture, an editor with blur and pixelate, and export to file, clipboard, email or other apps.
- **ShareX** began in 2007 as **ZScreen**. A rewrite called ZUploader started in 2010, and in 2012 the combined project was released as ShareX. It is free and open source, and it adds recording, GIF capture, uploads to many hosting services and simple automation.

**Cloud sharing.** Around the same time, sharing moved from files to links:
- **Jing** was released by TechSmith in November 2007. It captured a picture or a short video and could upload it to the web, returning a URL to share.
- **Gyazo**, formally released in 2007, uploads a capture and gives you a URL in one action.

Sharing by link made screenshots easy to pass around in chat and email. It also meant the image left the computer and was stored on someone else's server.

## 6. Text, long pages and video

Three features turned screenshots into something more than pictures:

- **Scrolling capture** stitches a long page or list into one image. Greenshot, for example, offered scrolling capture of web pages in Internet Explorer.
- **OCR (text recognition)** reads the text in a capture. Windows 11's Snipping Tool added **Text Actions** in 2023, including copying text and quickly redacting email addresses and phone numbers.
- **Screen recording** captures movement over time. ShareX records GIF and video, and Snipping Tool gained recording in Windows 11.

By the early 2020s, a capture tool could produce an image, the text inside it, a long stitched page or a video, all chosen and reviewed by a person.

## 7. The agentic shift

**AI assistants that need to see the screen.** Assistants are good at explaining errors, reviewing a design or walking someone through an app, but they can't see what is on your screen unless someone shows them. For a long time, that meant taking a screenshot and pasting or uploading it by hand.

**Computer-use agents.** In October 2024, Anthropic released *computer use* in public beta. It lets developers direct Claude to use a computer "by looking at a screen, moving a cursor, clicking buttons, and typing text". In January 2025, OpenAI released Operator, a research preview powered by its Computer-Using Agent, which "processes raw pixel data" from screenshots and uses a virtual mouse and keyboard. These agents work in a loop of looking at screenshots, deciding and acting.

**A standard way to connect tools.** On November 25, 2024, Anthropic open-sourced the **Model Context Protocol (MCP)**, "an open standard for connecting AI assistants to the systems where data lives". An assistant (the MCP client) can call tools offered by an MCP server. The MCP specification says that for trust and safety "there SHOULD always be a human in the loop with the ability to deny tool invocations", and that apps should show confirmation prompts.

**Privacy questions about screen capture.** In May 2024, Microsoft announced **Recall** for Copilot+ PCs, which takes "images of your active screen every few seconds" so you can search what you have seen. Security researchers raised concerns. In June 2024, researcher Kevin Beaumont reported that the preview stored its data in a plain-text database, and the UK's Information Commissioner's Office made inquiries. Microsoft delayed the preview, and in June 2024 said Recall would be opt-in. In September 2024 it described a redesigned architecture: opt-in, encrypted snapshots, and access protected by Windows Hello. The debate showed how sensitive a record of the screen can be.

**MCP security.** In April 2025, Invariant Labs described "tool poisoning" attacks, where hidden instructions in an MCP server's tool descriptions can push an agent to leak data or take actions the user didn't intend. Connecting an agent to tools, including tools that can see the screen, needs care about which tools are trusted and what they are allowed to do.

The common thread: when software, not a person, decides to capture the screen, the old assumptions no longer hold. Nobody pressed a key, nobody chose the area, and nobody checked what else was visible.

## 8. Why it matters: consented, limited, auditable capture

Agents need to see the screen, but raw screen access is a poor fit for that:

- **The whole screen is more than the task.** A full-screen capture can include other windows, chat messages, notifications, email addresses and customer data that the agent didn't need.
- **Nobody approved it.** If an agent captures on its own, the person at the PC may not know what was captured or when.
- **There is no record.** Without a log, it's hard to tell later what an assistant asked for and what it received.
- **The agent can be misled.** Instructions hidden in web pages, documents or tool descriptions can push an agent to do things the user didn't ask for, so limits should not depend on the agent behaving well.

**Structured, consented, auditable capture** means the agent asks for a specific thing (one window, one area), the person approves it, the tool limits what the agent can reach, and every request is recorded.

Snipwell answers this with a local MCP connector, `snipwell-mcp.exe`, and these safeguards (Snipwell 1.2 and later, including the current 1.3.18):

| Need | How Snipwell handles it |
| --- | --- |
| Structured requests | The assistant names what it wants: `list_windows`, then `capture_window` by `window_id`, `title`, `app` or `target: "active"`, or `capture_region` / `capture_screen`. A window is captured on its own, even when other windows cover it. |
| Consent | Assistant access is **off by default**. Every capture shows a Snipwell prompt naming which assistant wants what, with **Allow once**, **Allow for this session** or **Deny**. Unanswered prompts are denied after 60 seconds. |
| Limits | The connector uses stdio only and opens no network port. Assistants can read saved images only inside the Snipwell captures folder. Rate limits cap requests and captures per minute. Snipwell 1.2 assistants can't record video or change settings. |
| Audit | Every assistant request is written to a local activity log (**Settings > AI assistants > View activity log**) with its outcome, and a tray icon shows when an assistant is connected. |
| IT control | The Group Policy value `DisableAiAssistants` turns assistant access off on managed PCs. |
| Privacy | Snipwell is offline, with no account, no uploads and no telemetry. An approved image goes only to the assistant that asked for it, and that assistant's own privacy terms then apply. |

That is the idea behind Snipwell's tagline: **The screenshot tool your AI assistant can safely use.**

```mermaid
flowchart LR
    subgraph Old["Raw screen access"]
        A1[Agent] --> A2["Takes a screenshot of the whole screen"]
        A2 --> A3["Other windows, chats and notifications may be included"]
        A3 --> A4["No prompt for the person at the PC"]
        A4 --> A5["No record of what was captured"]
    end
    subgraph New["The Snipwell way"]
        B1[Assistant] --> B2["Asks Snipwell for one window, area or display"]
        B2 --> B3{"Checks: access on, IT policy, rate limits"}
        B3 --> B4{"Consent prompt: Allow once, Allow for session, Deny"}
        B4 -->|allowed| B5["Only the requested window or area, saved in the captures folder"]
        B4 -->|denied| B6["Nothing captured"]
        B3 --> B7[(Local activity log)]
        B4 --> B7
    end
```

```mermaid
sequenceDiagram
    autonumber
    actor User as Person at the PC
    participant Assistant as AI assistant
    participant MCP as snipwell-mcp.exe
    participant Guard as Safety checks
    participant Log as Activity log
    participant Core as Snipwell capture
    Assistant->>MCP: tools/call list_windows
    MCP->>Log: record list_windows
    MCP-->>Assistant: open windows (titles, apps, ids)
    Assistant->>MCP: tools/call capture_window (window_id)
    MCP->>Guard: access on? policy? rate limit?
    Guard->>Log: record request
    Guard->>User: Snipwell prompt - which assistant wants which window
    User-->>Guard: Allow once / Allow for session / Deny
    alt allowed
        Guard->>Core: capture that window only
        Core-->>MCP: PNG, saved in the captures folder
        MCP->>Log: record allowed
        MCP-->>Assistant: image and capture_id
    else denied or no answer in 60 s
        MCP->>Log: record denied
        MCP-->>Assistant: error - the person declined this request
    end
```

## 9. How the job changed

```mermaid
flowchart LR
    S1["Human shortcut<br/>Print Screen, Command-Shift-3<br/>pixels to clipboard or disk"]
    S2["Capture tool and editor<br/>region or window, arrows, blur, save"]
    S3["Cloud share<br/>upload and send a link"]
    S4["Smart capture<br/>OCR, scrolling capture, recording"]
    S5["Agent tool<br/>an assistant asks, a person approves,<br/>the tool limits and logs"]
    S1 --> S2 --> S3 --> S4 --> S5
```

Each step added a capability, and each step changed who is in control. With a shortcut, a person chose everything. With editors and sharing, a person still chose, but images could leave the PC. With agents, software can ask for captures, so the tool has to put the person back in control: approve, limit and record.

## 10. Examples with an AI assistant

These examples use the tools in **Snipwell 1.2**. Each one starts with what you say to your assistant. The assistant then sends MCP `tools/call` requests. Image content is shortened to `...`. Before you start, turn on **Settings > AI assistants > Let AI assistants use Snipwell**. More examples are in [EXAMPLES.md](EXAMPLES.md).

### Example 1: Bug report

**You say:** *"Capture the window I'm working in, read the error message, and write a bug report."*

The assistant asks for the active window:

```json
{ "name": "capture_window", "arguments": { "target": "active" } }
```

Snipwell shows a prompt naming the assistant and the window. You click **Allow once**. The assistant gets the image and details such as:

```json
{
  "source": "window",
  "matched": "foreground",
  "title": "Snipwell Sample A - Invoice 1042",
  "method": "window_content",
  "width": 882, "height": 511,
  "saved_to_library": true,
  "capture_id": "2026-12/Snipwell AI 2026-12-14 05-30-56 window.png"
}
```

It then reads the text with on-device OCR:

```json
{ "name": "read_text", "arguments": { "capture_id": "2026-12/Snipwell AI 2026-12-14 05-30-56 window.png" } }
```

```json
{ "capture_id": "2026-12/Snipwell AI 2026-12-14 05-30-56 window.png",
  "text": "INVOICE 1042\nCustomer: Jordan Sample\nEmail: jordan@example.com\n..." }
```

**Result:** the assistant writes a bug report with the window title, the error text and the steps you described. Only that window was captured, you approved it, and the request is in the activity log.

### Example 2: How-to guide

**You say:** *"Make a how-to guide for this invoice window. Blur the email address and put an arrow on the total."*

```json
{ "name": "capture_window", "arguments": { "title": "Invoice" } }
```

After you approve, the assistant marks up the capture. The original is kept and a new annotated copy is saved:

```json
{ "name": "annotate_capture", "arguments": {
  "capture_id": "2026-12/Snipwell AI 2026-12-14 05-30-56 window.png",
  "annotations": [
    { "type": "blur", "x": 30, "y": 200, "width": 560, "height": 60 },
    { "type": "arrow", "x1": 600, "y1": 420, "x2": 380, "y2": 330 },
    { "type": "text", "x": 600, "y": 430, "text": "Total due", "size": 24 }
  ] } }
```

**Result:** a marked-up copy for the guide, with the email address blurred in the image and in the saved copy, plus numbered steps written by the assistant.

### Example 3: UI review

**You say:** *"Review the settings window of my app. Box anything that's hard to read."*

The assistant finds the window first:

```json
{ "name": "list_windows", "arguments": { "filter": "Settings" } }
```

Then it captures it by id:

```json
{ "name": "capture_window", "arguments": { "window_id": "0x1639A6" } }
```

After you approve, it marks the problems it finds:

```json
{ "name": "annotate_capture", "arguments": {
  "capture_id": "2026-12/Snipwell AI 2026-12-14 05-30-56 window.png",
  "annotations": [
    { "type": "box", "x": 30, "y": 300, "width": 340, "height": 60, "color": "yellow" },
    { "type": "highlight", "x": 30, "y": 80, "width": 300, "height": 50, "color": "#FFD100" }
  ] } }
```

**Result:** an annotated image and a list of UI issues. If the window you want is minimized, the assistant can ask again with `restore: true`. The prompt says so, and if you deny it, the window stays minimized.

## Sources

- Print Screen key: https://en.wikipedia.org/wiki/Print_Screen
- Original IBM PC keyboard (1981): https://www.os2museum.com/wp/pc-keyboard-the-first-five-years/
- Mac Command-Shift-3 and Command-Shift-4 history: https://apple.stackexchange.com/questions/4140/where-does-command-shift-3-or-command-shift-4-for-taking-screen-captures-origi
- macOS Mojave screenshots (2018): https://appleinsider.com/articles/18/10/01/inside-macos-mojave-how-to-use-apples-new-screenshots-feature
- Snagit: https://en.wikipedia.org/wiki/Snagit
- Skitch (2007): https://www.macworld.com/article/213912/evernote_acquires_skitch_drops_price.html
- Snipping Tool history: https://en.wikipedia.org/wiki/Snipping_Tool
- Windows 10 October 2018 Update: https://blogs.windows.com/windowsexperience/2018/10/02/find-out-whats-new-in-windows-and-office-in-october/
- Snipping Tool text actions (2023): https://blogs.windows.com/windows-insider/2023/09/14/new-updates-for-snipping-tool-and-phone-link-begin-rolling-out-to-windows-insiders/
- Snipping Tool recording (2023): https://blogs.windows.com/windows-insider/2023/08/31/new-updates-for-snipping-tool-and-notepad-for-windows-insiders/
- Snipping Tool shapes (2024): https://blogs.windows.com/windows-insider/2024/02/08/snipping-tool-and-notepad-updates-begin-rolling-out-to-windows-insiders/
- Snipping Tool Quick markup and Ask Copilot (2025): https://blogs.windows.com/windows-insider/2025/09/17/paint-snipping-tool-and-notepad-app-updates-begin-rolling-out-to-windows-insiders/
- Greenshot: https://en.wikipedia.org/wiki/Greenshot
- ShareX: https://en.wikipedia.org/wiki/ShareX
- Jing: https://en.wikipedia.org/wiki/Jing_(software)
- Gyazo: https://corp.helpfeel.com/news/pressrelease-20250123
- Windows Recall announcement: https://arstechnica.com/gadgets/2024/05/microsofts-new-recall-feature-will-record-everything-you-do-on-your-pc/
- Recall security concerns (June 2024): https://www.theverge.com/2024/6/3/24170305/microsoft-windows-recall-ai-screenshots-security-privacy-issues
- Recall updates (June 2024): https://blogs.windows.com/windowsexperience/2024/06/07/update-on-the-recall-preview-feature-for-copilot-pcs/
- Recall security and privacy architecture (September 2024): https://blogs.windows.com/windowsexperience/2024/09/27/update-on-recall-security-and-privacy-architecture/
- Claude computer use (October 2024): https://www.anthropic.com/news/3-5-models-and-computer-use
- Model Context Protocol (November 2024): https://www.anthropic.com/news/model-context-protocol
- MCP tools specification, human in the loop: https://modelcontextprotocol.io/specification/2025-11-25/server/tools
- OpenAI Computer-Using Agent and Operator (January 2025): https://openai.com/index/computer-using-agent/
- MCP tool poisoning (April 2025): https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks
