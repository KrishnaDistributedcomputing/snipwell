# Snipwell for VS Code

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

**The screenshot tool your AI assistant can safely use.**

Write specs with **tagged screenshots**. Add Snipwell captures (or any image) to your workspace, give each one a stable id, tags and a requirement, reference them in markdown, generate a figure index, and ask Copilot to find them: *"Find the screenshots tagged login."*

The extension also connects [Snipwell](https://github.com/KrishnaDistributedcomputing/snipwell), a Windows screen capture app, to the AI assistants in VS Code, so an assistant can ask Snipwell for captures with your permission.

> The extension never captures anything itself. Captures go through Snipwell and its permission prompt. Spec images and metadata stay in your workspace.

![The Snipwell extension page in VS Code](media/docs/01-install.png)

*The Snipwell extension installed in VS Code, showing its description page.*

## Spec workflow

1. **Capture** with Snipwell (PrintScreen), or use an image file or the clipboard image.
2. **Add capture to spec**: run **Snipwell: Add capture to spec**, pick the image, then enter an id, title, tags, a feature or requirement ID and notes.
3. **Reference** it in your spec: type `snip:` in a markdown file, or right-click the image in the **Spec images** panel.
4. **Organise** with the **Spec images** panel (Snipwell icon in the Activity Bar): group by tag or requirement, filter, preview, edit, rename or delete.
5. **Index**: run **Snipwell: Generate figure index**.
6. **Ask Copilot** to find tagged screenshots.

![Spec images panel grouped by tag](media/docs/05-panel.png)

*The Spec images panel, grouped by tag.*

![Typing snip: offers the spec image ids](media/docs/06-completion.png)

*Typing snip: in a spec offers the ids to insert.*

![Hovering a reference shows the thumbnail](media/docs/07b-hover-thumbnail.png)

*Hovering over a reference shows the image thumbnail and its metadata.*

![Figure index preview](media/docs/09-figure-index.png)

*The generated figure index.*

### What gets stored

The image is copied to `specs/assets/<id>.png` (setting `snipwell.specAssetsFolder`), with a metadata file `<id>.png.snip.json` beside it:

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

A reference is a standard markdown image, so it renders anywhere:

```markdown
<code>!&#91;Login error](assets/login-error.png "snip:login-error")</code>
```

## Examples

| You do or ask | What happens |
| --- | --- |
| Run **Add capture to spec**, pick a recent capture, id `login-error`, tags `login, error`, requirement `REQ-12` | The image is copied to `specs/assets/login-error.png` and `login-error.png.snip.json` is written with the metadata, a SHA-256 hash and the size. If Snipwell recorded the app for that capture, it is kept as the source app. |
| In `specs/login-flow.md`, type `snip:log` | A list of matching ids appears. Choosing one inserts <code>!&#91;Login error](assets/login-error.png "snip:login-error")</code>. |
| Hover over the reference | A tooltip shows the thumbnail, title, tags, requirement, notes, size and the files that use it. |
| Ctrl+Click the reference | The image opens. |
| Type `snip:logn` by mistake | A warning says the id is unknown. |
| Run **Rename spec image id**, `login-error` to `login-failed` | After you confirm, the files are renamed and every `snip:login-error` in workspace markdown becomes `snip:login-failed`, with links pointed at the new file name. |
| Run **Delete spec image** | After you confirm, the image and metadata go to the Recycle Bin. The confirmation lists the files that reference it. |
| Run **Generate figure index** | `specs/figures.md` gets a table of id, title, tags, requirement and used-in files. Running it again updates only that table. |
| Ask Copilot: "Find the screenshots tagged login." | Copilot calls **Find Snipwell spec images** and gets the matching images with ids, tags, paths and ready-to-paste references. |
| Ask Copilot: "Which spec images cover REQ-12? Cite them in the spec." | The tool filters by requirement and returns references to paste. |
| Ask Copilot: "Capture the window I'm working in and tell me what you see." | Snipwell shows its permission prompt. After you allow it, Copilot receives the picture. |

### Sample prompts for capturing with Copilot agent mode

These use Snipwell's capture tools (see below). Tool names show what happens behind the scenes.

- **Active window:** "Capture the window I'm working in and describe it." (`capture_window` with `target: "active"`)
- **Window by app:** "Capture my Chrome window and explain the error on the page." (`capture_window` with `app`)
- **Read text:** "Capture the terminal and read the text in it." (`read_text`, on-device OCR)
- **Redact and mark up:** "Hide every email address and add a red arrow pointing at the Sign in button." (`edit_capture` with `redact_text` and `arrow`; the original is kept)
- **Before and after:** "Capture my app, I'll change it, capture again and show what changed." (`compare_captures`)
- **Library:** "Find this week's Chrome captures and save a JPG copy of the latest." (`search_captures`, then `export`)

## Features

- **Spec images with metadata:** id, title, tags, requirement, notes, source, hash and size, all local.
- **Panel:** tree view grouped by tag or by requirement, with search and filter, click to preview, right-click to insert a reference, edit, rename or delete.
- **Markdown support:** `snip:` completion, hover with thumbnail and metadata, Go to Definition, and warnings for broken or unknown ids.
- **Rename with reference updates** (after confirmation) and **delete to the Recycle Bin** (after confirmation).
- **Figure index** table.
- **Copilot tool** `snipwell_findSpecImages` to find and cite tagged screenshots.
- **Help and walkthrough:** **Snipwell: Open help** and **Get started with Snipwell specs**.
- **Snipwell connection:** registers Snipwell's local connector as an MCP server through VS Code's official API, with a status bar item showing whether AI assistant access is on, off or blocked by IT, and commands for status, captures folder, activity log, Snipwell settings and documentation.

## Connecting Snipwell's capture tools

1. Install Snipwell 1.3 or newer for Windows 10 or 11.
2. In Snipwell, open **Settings > AI assistants** and turn on **Let AI assistants use Snipwell** (off by default).
3. In Copilot Chat, choose **Agent** mode and make sure the **Snipwell** tools are enabled. Trust the server named "Snipwell" if asked.

Safety: access is off by default; Snipwell asks you before every capture in its own window; a Snipwell icon shows in the notification area while an assistant is connected; every request is written to a local activity log; assistants work only inside Snipwell's captures folder and are rate limited; organisations can turn access off with Group Policy.

**Restricted Mode.** If the workspace is not trusted, the extension offers limited support: it does not offer Snipwell as an MCP server, and the spec commands that add, change, rename, delete, insert or generate files are turned off until you trust the workspace. Browsing, preview, hover and diagnostics keep working. For step-by-step hardening with samples, see [Security best practices](https://github.com/KrishnaDistributedcomputing/snipwell/blob/main/docs/SECURITY-BEST-PRACTICES.md). See [VS Code and Visual Studio security configuration](https://github.com/KrishnaDistributedcomputing/snipwell/blob/main/docs/VSCODE-SECURITY.md).

## Install

For a step-by-step picture guide, see [Install the VS Code extension](https://github.com/KrishnaDistributedcomputing/snipwell/blob/main/docs/INSTALL-VSCODE-EXTENSION.md). In short: open the **Extensions** view in VS Code (Ctrl+Shift+X), search for `snipwell`, pick **Snipwell: Snip & Share Screenshots with AI Agents** by **Apps By Krishna**, and click **Install**. You can also press Ctrl+P and run `ext install krishna-venkataraman.snipwell`, or install the `.vsix` file from the [latest release](https://github.com/KrishnaDistributedcomputing/snipwell/releases/latest).

## Requirements

The current Snipwell Windows app release is **1.3.19**, on the [latest release](https://github.com/KrishnaDistributedcomputing/snipwell/releases/latest).

- VS Code 1.101 or newer.
- For the Snipwell connection and status features: Windows 10 or 11 (64-bit) and [Snipwell 1.3 or newer](https://github.com/KrishnaDistributedcomputing/snipwell/releases/latest). The spec features work with image files on any platform; recent Snipwell captures and clipboard images are Windows features.
- An open folder or workspace for spec images.

## Settings

| Setting | What it does |
| --- | --- |
| `snipwell.specAssetsFolder` | Where spec images and metadata go (default `specs/assets`). |
| `snipwell.specIndexFile` | The figure index file (default `specs/figures.md`). |
| `snipwell.specDiagnostics` | Warn about broken or unknown references (default on). |
| `snipwell.showStatusBar` | Show the AI access indicator (default on). |
| `snipwell.notifyIfNotInstalled` | Notify when Snipwell isn't found (default on). |
| `snipwell.mcpPath` | Full path to `snipwell-mcp.exe` for unusual installs. Machine-level only. |

## Help and FAQ

Run **Snipwell: Open help** for the full guide, or open **Help > Welcome > Get started with Snipwell specs**.

**Do I need Snipwell installed to use spec images?** No. You can add any image file. Recent captures and clipboard images need Snipwell or Windows.

**Where is my metadata?** In `.snip.json` files next to the images in your workspace. Commit them with your repository if you like.

**Why is my id refused?** Ids are lower-case slugs (letters, digits, single hyphens) and must be unique.

**Can I edit metadata by hand?** Yes. Edit the `.snip.json` file; the panel refreshes.

**What happens to references when I rename an id?** They are updated in workspace markdown after you confirm. Save unsaved files first, and review the changes.

**Does delete remove files permanently?** No, it moves them to the Recycle Bin (the trash on other systems).

**Can Copilot change my spec images?** The spec images tool only reads. Copilot's own editing tools follow their usual permissions.

**Does the extension capture my screen?** No. Captures happen in Snipwell, after its permission prompt.

**Why don't I see Snipwell tools in Copilot?** Check Agent mode, the tools list, and **MCP: List Servers**. See the help page.

## Privacy

- **No telemetry.** The extension collects and sends no usage data, crash reports or identifiers, and has no telemetry dependencies.
- **No network calls.** The extension itself makes none. It opens a web page only when you click a link or button such as "Get Snipwell" or "Open documentation".
- Spec images and metadata stay in your workspace. It reads Snipwell's local settings and activity log and never writes to them. It reads the clipboard image only when you choose **Clipboard image**.

## Links

- [Snipwell on GitHub](https://github.com/KrishnaDistributedcomputing/snipwell) (docs, releases, feedback)
- [Install the VS Code extension: picture guide](https://github.com/KrishnaDistributedcomputing/snipwell/blob/main/docs/INSTALL-VSCODE-EXTENSION.md)
- [Security best practices](https://github.com/KrishnaDistributedcomputing/snipwell/blob/main/docs/SECURITY-BEST-PRACTICES.md) (step-by-step, with samples)
- [Report a problem or give feedback](https://github.com/KrishnaDistributedcomputing/snipwell/issues/new/choose)

## Feedback

- [Report a bug or suggest a feature](https://github.com/KrishnaDistributedcomputing/snipwell/issues/new/choose) on GitHub. Please remove private details first and do not attach screenshots that contain personal information.
- Questions and reviews: use the **Q & A** and **Ratings & Review** tabs of the [Marketplace page](https://marketplace.visualstudio.com/items?itemName=krishna-venkataraman.snipwell).
- In the Snipwell app, **Help > Send feedback** opens the same GitHub issue chooser.
- Security problems: do not use a public issue. See [Reporting a vulnerability](https://github.com/KrishnaDistributedcomputing/snipwell/blob/main/docs/SECURITY.md#15-reporting-a-vulnerability).

## Connect

Created by [Krishna Venkataraman](https://www.linkedin.com/in/krishnavenk/), connect on LinkedIn.
