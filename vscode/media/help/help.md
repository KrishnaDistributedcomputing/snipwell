# Snipwell for VS Code: help

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

*The screenshot tool your AI assistant can safely use.*

This page is part of the Snipwell extension and is read-only.

The extension helps you **write specs with tagged screenshots**: add captures to your workspace, give each one an id, tags and a requirement, reference them in markdown, and let Copilot find them. It also connects Snipwell's local capture tools to the AI assistant in VS Code.

- [The spec workflow](#the-spec-workflow)
- [Commands](#commands)
- [Metadata file](#metadata-file)
- [References in markdown](#references-in-markdown)
- [Figure index](#figure-index)
- [Asking Copilot](#asking-copilot)
- [Connecting Snipwell's capture tools](#connecting-snipwells-capture-tools)
- [Sample prompts for capturing with Copilot](#sample-prompts-for-capturing-with-copilot)
- [What each permission choice means](#what-each-permission-choice-means)
- [Privacy](#privacy)
- [Troubleshooting](#troubleshooting)

## The spec workflow

1. **Capture.** Take screenshots with Snipwell (PrintScreen), or use any image file or clipboard image.
2. **Add and tag.** Run **Snipwell: Add capture to spec**. Pick the image, then enter an **id** (a slug such as `login-error`), a **title**, **tags**, a **feature or requirement ID** and **notes**. The image is copied to `specs/assets` (setting `snipwell.specAssetsFolder`) as `<id>.png`, next to a metadata file `<id>.png.snip.json`. The original capture is left where it was.
3. **Reference.** In your spec markdown, type `snip:` and choose an id, or right-click the image in the **Spec images** panel and choose **Insert spec image reference**.
4. **Organise.** Use the **Snipwell** icon in the Activity Bar to browse images by tag or by requirement, filter them, preview them, edit metadata, rename ids or delete images.
5. **Index.** Run **Snipwell: Generate figure index** to write a table of all spec images.
6. **Ask Copilot.** "Find the screenshots tagged login."

![Add capture to spec: choose the image](../docs/03-add-capture.png)

*Add capture to spec: choose a recent Snipwell capture or an image file. On Windows, a clipboard image is offered too.*

![Add capture to spec: the id](../docs/04-tag-metadata.png)

*Step 1 of 5: the stable id. Title, tags, requirement and notes follow.*

![Spec images panel](../docs/05-panel.png)

*The Spec images panel, grouped by tag.*

## Commands

Open the Command Palette (Ctrl+Shift+P) and type "Snipwell".

| Command | What it does |
| --- | --- |
| **Snipwell: Add capture to spec** | Copy a recent Snipwell capture, an image file or the clipboard image into the spec assets folder and record its metadata. |
| **Snipwell: Insert spec image reference** | Insert a markdown reference to a spec image at the cursor. |
| **Snipwell: Edit spec image metadata** | Change the title, tags, requirement or notes. |
| **Snipwell: Rename spec image id** | Rename the id and the file, and update references in markdown files after you confirm. |
| **Snipwell: Delete spec image** | Move the image and its metadata to the Recycle Bin after you confirm. References to it are then flagged. |
| **Snipwell: Preview spec image** | Open the image. |
| **Snipwell: Open spec image metadata file** | Open the `.snip.json` file. |
| **Snipwell: Generate figure index** | Write or update the figure index table. |
| **Snipwell: Filter spec images** / **Clear spec image filter** | Search the panel. |
| **Snipwell: Group spec images by tag** / **by requirement** | Change the panel grouping. |
| **Snipwell: Open help** | Opens this page. |
| **Snipwell: Open getting started walkthrough** | Opens the step-by-step walkthrough. |
| **Snipwell: Check status** | Shows the Snipwell connector, its version, whether AI access is on, and which assistants are set up. |
| **Snipwell: Open captures folder** | Opens the folder where Snipwell saves captures. |
| **Snipwell: Show assistant activity log** | Opens a read-only, newest-first view of every assistant request. |
| **Snipwell: Open Snipwell settings** | Starts the Snipwell app. Go to Settings > AI assistants there. |
| **Snipwell: Open documentation** | Opens the Snipwell documentation on GitHub in your browser. |

## Metadata file

Each spec image has a sidecar `<image>.snip.json`:

```json
{
  "schema": 1,
  "id": "login-error",
  "title": "Login error",
  "tags": ["login", "error"],
  "requirement": "REQ-12",
  "notes": "Shown after a wrong password.",
  "created": "2026-12-14T12:00:00.000Z",
  "source": { "kind": "snipwell", "file": "Snipwell 14 Dec 2026.png", "app": "chrome" },
  "sha256": "…",
  "width": 1280,
  "height": 720
}
```

- `id` is unique in the assets folder. Only lower-case letters, digits and single hyphens are allowed.
- `source` says where the image came from (`snipwell`, `file` or `clipboard`). If Snipwell's own sidecar (`<capture>.kcap.json`) records the app, it is copied to `source.app`. Snipwell does not record the window title today.
- `sha256`, `width` and `height` describe the copied image.
- You can also edit the file by hand. The panel refreshes when it changes.

## References in markdown

A reference is a standard markdown image, so it renders on GitHub and anywhere else:

```markdown
![Login error](assets/login-error.png "snip:login-error")
```

The title `"snip:login-error"` is what marks it as a reference. These also count: a link with a `snip:` title, and the text `snip:login-error` (including in backticks). References inside code blocks are ignored.

- **Completion:** type `snip:` in a markdown file and pick an id.
- **Hover:** shows the thumbnail, title, tags, requirement, notes, size, source and the files that use it.
- **Go to Definition** (Ctrl+Click or F12): opens the image.
- **Diagnostics:** warn about unknown ids, missing image files, and references whose image path points at a different file. Turn them off with `snipwell.specDiagnostics`.
- **Rename id:** the image and metadata files are renamed, every `snip:old` becomes `snip:new`, and links to the old file name are updated. You confirm first. Save unsaved markdown files before renaming. Review and save the changed files afterwards.
- **Delete:** moves the image and metadata to the Recycle Bin. It never deletes permanently.

![Completion after typing snip:](../docs/06-completion.png)

*Typing snip: lists the spec image ids.*

![Hover thumbnail](../docs/07b-hover-thumbnail.png)

*Hovering over a reference shows the thumbnail.*

![Hover metadata](../docs/07-hover.png)

*The same hover also lists tags, requirement, notes, size, source, where it is used and the file.*

![Diagnostics for an unknown id](../docs/08-diagnostics.png)

*An unknown id is flagged in the editor and in the Problems panel.*

![Figure index](../docs/09-figure-index.png)

*The generated figure index.*

## Figure index

**Snipwell: Generate figure index** writes a table to `specs/figures.md` (setting `snipwell.specIndexFile`):

| ID | Title | Tags | Requirement | Used in |
| --- | --- | --- | --- | --- |
| `login-error` | Login error | login, error | REQ-12 | `specs/login-flow.md` |

The generated part sits between `<!-- snipwell-figure-index:start -->` and `<!-- snipwell-figure-index:end -->`. Running it again replaces only that part, so your own text around it is kept. The index file itself is not counted as a "used in" file.

## Asking Copilot

The extension adds a read-only tool, **Find Snipwell spec images** (`snipwell_findSpecImages`, reference `#specImages`). In Copilot Chat Agent mode you can ask:

- "Find the screenshots tagged login."
- "Show the spec images for requirement REQ-12."
- "Which screenshots show the settings page? Give me the markdown to insert them."
- "List spec images that aren't used in any spec file yet."

The tool can filter by tag, tags, requirement and text, and returns each match's id, title, tags, requirement, path, a ready-to-paste reference and the files that use it. It reads only your workspace.

## Connecting Snipwell's capture tools

The extension also registers Snipwell's local connector, `snipwell-mcp.exe`, with VS Code as an MCP server, so an assistant can ask Snipwell to capture windows and screens.

1. Install Snipwell 1.3 or newer for Windows 10 or 11 (the current release is 1.3.18).
2. In Snipwell, open **Settings > AI assistants** and turn on **Let AI assistants use Snipwell**. It is off by default.
3. Run **Snipwell: Check status**.
4. Open Copilot Chat, choose **Agent** mode, and make sure the Snipwell tools are enabled.
5. Ask for a capture and approve the Snipwell prompt.

1. VS Code starts the connector over standard input and output. It opens no network port.
2. Copilot calls a Snipwell tool, such as `capture_window`.
3. Snipwell checks that access is on, that IT policy allows it, and that the tool is allowed. Then it shows a **permission prompt** on your screen.
4. If you allow it, Snipwell takes the capture and gives it to Copilot. By default the full-size picture is also saved in your Snipwell captures folder.
5. Every request is written to the local activity log.

The extension itself never captures anything. It has no capture command, so every capture goes through Snipwell and its permission prompt.

Tools Snipwell 1.3 offers (only the ones that are switched on are listed to the assistant):

| Group | Tools |
| --- | --- |
| Always available | `get_capabilities` |
| Look at the screen | `list_displays`, `list_windows`, `capture_screen`, `capture_window`, `capture_region`, `read_text`, `sample_colors`, `compare_captures` |
| Work with saved captures | `list_recent_captures`, `get_capture`, `search_captures`, `edit_capture` (`annotate_capture` is an older alias), `export`, `update_capture` |
| Show in the app | `open_in_snipwell` |
| Off by default | `delete_capture` (Recycle Bin), `copy_to_clipboard` |

## Sample prompts for capturing with Copilot

Write requests in plain words. Copilot picks the tools. The tool names below show what happens behind the scenes.

### Capture the active window

> Capture the window I'm working in and tell me what you see.

Copilot calls `capture_window` with `target: "active"`, which is the window you are working in. Snipwell's own windows are skipped. Snipwell asks you first, then returns the picture. The window is captured on its own, so other windows covering it don't appear (unless Windows falls back to a screen grab, in which case the result says so).

If the window is minimized, the assistant is told so. It can ask again with restore, and the prompt will say that Snipwell will restore the window briefly.

### Capture a window by app

> Capture my Chrome window and explain the error on the page.

Copilot calls `capture_window` with `app: "chrome"` (the process name, with or without `.exe`). If several windows of that app are open, Snipwell captures the front-most visible one and lists the others, so Copilot can ask you which you meant. You can also name a window by its title: "Capture the window called Build log".

### Read text from a capture

> Capture the terminal window and read the text in it, word for word.

Copilot can capture with text recognition turned on, or call `read_text` on a saved capture. Text recognition runs on your PC with Windows OCR. `read_text` can also read just a rectangle of the image, or find a phrase and return where it is. If you turned on **Also ask before an assistant opens saved captures**, reading a saved capture asks you too.

### Redact an email and add arrows

> Capture the browser window, hide every email address, and add a red arrow pointing at the Sign in button.

Copilot captures the window, then calls `edit_capture` with:

- `redact_text` with category `email`, which finds email addresses with OCR and covers them with a solid block;
- `arrow`, or a `box` placed with `around_text: { "text": "Sign in" }`, which finds the words in the image.

The original capture is never changed; the edit is saved as a new file. If one operation fails, nothing is written. Redaction depends on OCR, so check the result before you share it, and don't rely on it alone for very sensitive images. For secrets, a solid `redact` is safer than `blur`.

### Compare before and after

> Capture my app now. I'll change the layout. Then capture it again and show me what changed.

Copilot takes two captures of the same window and calls `compare_captures` with the earlier and later capture. It returns the percentage that changed, the changed areas (largest first), and a picture with the changes outlined. It shows **where** things changed, not **what**. Copilot can then use `read_text` on a changed area to read it. A clock or spinner can be left out with the `ignore` option.

### Find a capture in the library and export it

> Find the window captures from Chrome I made this week, and save a JPG copy of the latest one.

Copilot calls `search_captures`, which can filter by words in the file name or tags, by kind (`screen`, `window`, `region`, `edit`, `export` and others), by app, by date, and by who made it (you or an assistant). It returns details only, no pictures. Then `export` saves a PNG or JPG copy inside the captures folder, in an `Exports` folder by default. Files are only ever written inside the captures folder.

Snipwell also offers ready-made workflows (prompts) called `bug_report`, `how_to_guide` and `ui_review`.

## What each permission choice means

These choices appear in Snipwell's own prompt when an assistant asks for a capture. The prompt is titled **Snipwell** and says which assistant is asking and what it wants. The assistant's name is what the assistant reports about itself, so treat it as a label. **Deny is the default button.**

| Choice | What happens |
| --- | --- |
| **Allow once** | This one request goes ahead. The next request asks again. |
| **Allow for this session** | This request goes ahead, and later requests of the **same kind** don't ask again until the assistant disconnects, or until you choose **Revoke "allow for this session" permissions** from the Snipwell icon in the notification area. "Same kind" means full-screen captures, area captures, or window captures of one app. It is never offered for the clipboard, for changing your own captures, or for recycling your own captures. You can hide this choice in Snipwell's settings so every capture asks. |
| **Deny** | Nothing is captured, read, changed or copied. Pressing Esc or closing the prompt also counts as Deny. |
| **No answer** | After 60 seconds by default (you can set 10 to 300 seconds in Snipwell), the request is denied automatically. The assistant is told it was denied. |

Only one prompt shows at a time. Other requests wait their turn.

## Security best practices

For a step-by-step guide with ready-to-copy settings, team policy, redaction prompts and checklists, read [Security best practices](https://github.com/KrishnaDistributedcomputing/snipwell/blob/main/docs/SECURITY-BEST-PRACTICES.md). VS Code settings are in [VS Code and Visual Studio security](https://github.com/KrishnaDistributedcomputing/snipwell/blob/main/docs/VSCODE-SECURITY.md).

## Privacy

- **Local only.** Spec images and metadata stay in your workspace. Nothing is uploaded.
- **No telemetry.** The extension and Snipwell collect and send no usage data.
- **No network calls by the extension**, except opening a link or page you click, such as "Get Snipwell" or "Open documentation".
- Snipwell itself makes no network connections. Captures stay on your PC in your captures folder.
- Once you allow a capture, the image goes to the assistant that asked for it, and from there to whichever AI model that assistant uses. That assistant's own privacy terms apply. The same is true of spec metadata that Copilot reads through the spec images tool.
- The extension reads Snipwell's settings and activity log and never writes to them. It reads the clipboard image only when you choose **Clipboard image**, and never changes the clipboard.

## Troubleshooting

### Snipwell isn't installed

The status bar shows **Snipwell: not installed**, and you get a notification with a **Get Snipwell** button. Install Snipwell 1.3 or newer from the [releases page](https://github.com/KrishnaDistributedcomputing/snipwell/releases/latest), then run **Snipwell: Check status**. If it is installed in an unusual place, set `snipwell.mcpPath` to the full path of `snipwell-mcp.exe`. Spec images can still be added from image files without Snipwell.

### Access is off

The status bar shows **Snipwell AI: off**, and the assistant gets `ACCESS_OFF`. Open Snipwell, go to **Settings > AI assistants** and turn on **Let AI assistants use Snipwell**. The tools stay listed while access is off; they just refuse.

If one tool is refused with `TOOL_DISABLED`, that tool or its group switch is off. Clipboard, delete and changing your own captures are off by default.

### Blocked by IT

The status bar shows **Snipwell AI: blocked by IT**, and the assistant gets `POLICY_BLOCKED`. Your organisation has turned AI assistant access off with Group Policy. You can't change this in Snipwell; ask your administrator.

### Tools not showing in Copilot

1. Run **Snipwell: Check status** to confirm Snipwell is found.
2. Make sure Copilot Chat is in **Agent** mode.
3. Click the **tools** icon in the chat input and tick the Snipwell tools, including **Find Snipwell spec images**.
4. Open the Command Palette, run **MCP: List Servers**, choose **Snipwell**, then **Start**. Accept the trust prompt if it appears.
5. Reload the VS Code window.
6. If you also used Snipwell's own **Connect** button for VS Code, Snipwell may appear twice. That is harmless; you can use **Disconnect** in Snipwell.

### Consent timeouts

If nobody answers the Snipwell prompt, it is denied after 60 seconds by default, and the assistant is told `CONSENT_DENIED`. Look for the prompt: it appears above other windows, but it can be on another screen. Ask again when you're ready to answer. An assistant should not retry a denied request unless you ask it to.

If prompts appear too often, you can choose **Allow for this session** when it is offered.

### Restricted Mode

If the workspace is not trusted, the extension runs with limited support. It does not offer Snipwell as an MCP server, and commands that add, change, rename, delete, insert or generate spec files show a note and do nothing. Trust the workspace to turn them on. Browsing, preview, hover and diagnostics keep working.

### Spec image problems

| Problem | What to do |
| --- | --- |
| "Open a folder or workspace first" | Spec images live in the workspace. Open a folder. |
| The id is refused | Use lower-case letters, digits and single hyphens, and an id that isn't used yet. |
| A warning in the panel names a `.snip.json` file | The metadata file is broken, its image is missing, or its id is used twice. Fix or remove it. |
| A reference is flagged as unknown | Check the id's spelling, or the image may have been deleted. |
| `snip:` shows no suggestions | Add a spec image first, and check the file is markdown. |
| Rename says to save files first | Save the listed markdown files, then rename again. |

### Other messages

| Code | Meaning |
| --- | --- |
| `TARGET_NOT_FOUND` | No window, app or display matched. Ask the assistant to list windows first. |
| `TARGET_MINIMIZED` | The window is minimized. Ask the assistant to restore it briefly, or restore it yourself. |
| `RATE_LIMITED` | Too many requests in a minute. Wait a moment. |
| `TEXT_NOT_FOUND` | Words the assistant wanted to mark weren't found in the image. |
| `REDACTION_NOT_FOUND` | Nothing matched what was meant to be hidden. |
| `APP_NOT_RUNNING` | Snipwell didn't pick up a request to show a capture. Open the app and try again. |

Check **Snipwell: Show assistant activity log** to see what was asked and why it was refused.

## Feedback

- [Report a bug or suggest a feature](https://github.com/KrishnaDistributedcomputing/snipwell/issues/new/choose) on GitHub. Please remove private details first and do not attach screenshots that contain personal information.
- Questions and reviews: use the **Q & A** and **Ratings & Review** tabs of the [Marketplace page](https://marketplace.visualstudio.com/items?itemName=krishna-venkataraman.snipwell).
- In the Snipwell app, **Help > Send feedback** opens the same GitHub issue chooser.
- Security problems: do not use a public issue. See [Reporting a vulnerability](https://github.com/KrishnaDistributedcomputing/snipwell/blob/main/docs/SECURITY.md#15-reporting-a-vulnerability).

## Connect

Created by [Krishna Venkataraman](https://www.linkedin.com/in/krishnavenk/), connect on LinkedIn.
