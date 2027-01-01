# Changelog

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

All notable changes to Snipwell, newest first. Version numbers follow the pattern major.minor.patch. Dates are 2026.

```mermaid
flowchart LR
    A["1.0.0<br/>13 Dec<br/>First release"] --> B["1.1.0<br/>13 Dec<br/>AI assistant connector,<br/>new name Snipwell"]
    B --> C["1.2.0<br/>14 Dec<br/>Clean window capture,<br/>one-click Connect"]
    C --> D["1.3.0<br/>14 Dec<br/>19 tools, edit_capture,<br/>admin policy"]
    D --> F["1.3.12<br/>16 Dec<br/>UI Spec Sheet,<br/>modern light look"]
    F --> G["1.3.13<br/>27 Dec<br/>Screen recording<br/>fixes"]
    G --> H["1.3.14<br/>31 Dec<br/>Print"]
    H --> I["1.3.15<br/>31 Dec<br/>File location<br/>menu"]
    I --> J["1.3.16<br/>31 Dec<br/>Blur strength<br/>and styles"]
    J --> K["1.3.17<br/>31 Dec<br/>Privacy, blur<br/>and UI polish"]
    K --> L["1.3.18<br/>31 Dec<br/>Safer saving<br/>and Editor toolbar"]
    L --> M["1.3.19<br/>31 Dec<br/>Rewritten Help<br/>and documentation"]
    F -.-> E["1.4 planned<br/>Recording and<br/>scroll capture"]
    class A,B,C safe
    class D core
    class F core
    class G core
    class H core
    class I core
    class J core
    class K core
    class L core
    class M core
    class E ext
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

<a id="whats-new-in-1319"></a>

## 1.3.19 (December 31, 2026)

This release rewrites the in-app Help, updates the welcome tour and refreshes the documentation.

### Changes

- **In-app Help rewritten with question-style answers.** About & Help (F1) opens with a definition of Snipwell and gives direct answers about capturing, annotating, saving, printing and troubleshooting. It covers the current Editor toolbar, Blur and solid fill, file locations and offline voice commands, and explains the difference between editable .kcap projects and .kcap.json tag files.
- **Updated welcome tour.** The welcome tour describes the current Capture, Library, Editor and Settings pages.
- **Print screen key notice.** The notice shown when Windows uses Print screen for its own screen capture describes the current options without changing Windows settings.
- **Documentation refresh.** The README, user guide and FAQ use consistent, current instructions. Detailed release notes are in this changelog, and the user guide adds a table of default settings.

<a id="whats-new-in-1318"></a>

## 1.3.18 (December 31, 2026)

This release keeps the original capture safe when you save a project, tightens a few file and launch checks, and gives the Editor toolbar grouped tools.

### Changes

- **Save project keeps the original.** Saving a project no longer writes over the capture's PNG. The original file stays as it was, and the project is written beside it as a .kcap file.
- **Safer file handling.** ffmpeg, Notepad and Explorer are started by their full path. Images are decoded only up to a size limit. An "open in Snipwell" request from an assistant opens only an image inside the captures folder, and old requests are ignored. Library rename refuses reserved Windows names such as CON, PRN, AUX, NUL, COM1-9 and LPT1-9. Saving into the library stays inside the library folder, even through links.
- **Editor toolbar.** Tools are grouped on soft coloured pills: Edit, Annotate, View and File. Buttons are 36x36. Blur shows an icon and the word "Blur". The active tool has a stronger shade and a 2px underline. Tooltips read "Name (Shortcut)" and open under their button. Undo, Redo and Select stay visible when the window is narrow; other tools move into the "..." menu. Copy stays the only solid teal button.
- **Blur options and zoom.** At 100% strength, Style and Rounded are disabled and the label reads "Solid fill, square corners". "Delete region" is at the far right in red. One zoom readout sits between - and +; click the percentage to return to 100%.
- **Assistants and the Library.** Assistants still open saved Library captures without asking first, as before.

### Screenshots

![Snipwell 1.3.18 Editor toolbar with grouped tools, Blur and Copy](docs/images/snipwell-1.3.18-editor-wide.png)

![Blur options at 100%: Style and Rounded disabled, solid fill with square corners](docs/images/snipwell-1.3.18-blur-100.png)

![Snipwell 1.3.18 Editor in a narrow window, with Undo, Redo and Select still visible](docs/images/snipwell-1.3.18-editor-narrow.png)

<a id="whats-new-in-1317"></a>

## 1.3.17 (December 31, 2026)

### Highlights: Privacy, honest blur and a cleaner layout

- **Copies stay on this PC.** Every image, text and colour copy from Snipwell is marked so Windows does not sync it to your other devices. Settings adds **Keep captures in clipboard history** (on by default); turning it off also keeps captures out of Win+V clipboard history.
- **Honest blur warning.** A caution bar ("Blur can leave text readable. For private details, use a solid fill.") shows whenever the Blur tool is active or a blur below 100% is selected, with a one-click **Use solid fill** button that sets strength to 100% and turns off Rounded.
- **Project warning.** Saving a project that contains a blurred area asks first ("This project still holds the original image"), defaulting to **Export image**, with **Save project** and **Cancel** options.
- **Private by design.** Help, the Store listing and the privacy policy share one plain statement: Snipwell captures, edits, records and reads text on this PC, with no account and no telemetry.
- **Capture page & Mini window.** Region, Window, Full screen and Scrolling tiles sit above the main Capture button (which follows the tile and shows the shortcut). The tiles share one setting with the Mini window. After capture offers Open editor, Copy and Save to library. The Mini window shows Edit after capture, Copy, Include cursor and Delay with its value.
- **Editor, Callouts & Accent.** Compact toolbar with Undo, Redo and Select pinned first, tooltips with shortcuts, file name and Saved/Unsaved status line, and Esc returning to Select. Callouts grow and wrap to keep text inside. Controls use the theme accent instead of Windows blue.
- **Library, Print, PrtSc & Settings.** Library menu puts Folder, Open file location and Copy file path first and Move to Recycle Bin last, with 7-second undo on removal. Print removes the duplicate Orientation option and renames Size to Image scaling. Settings detects if Windows uses PrtSc for its snipping tool and guides you without changing Windows settings, uses plain shortcut wording ("Select a shortcut to change it.") with one Change button per row, and renames Skin to Theme.

<a id="whats-new-in-1316"></a>

## 1.3.16 (December 31, 2026)

### Highlights: Blur with strength and style

Choose the Blur tool (or press B) and drag a rectangle over any part of the capture. The options row shows a Strength slider from 0% to 100% and a Style choice.

### New

- **Blur strength.** A slider from 0% to 100% (default 60%) with the value shown as a percentage. Changes show live on the selected blur region.
- **Blur styles.** Smooth blur, Pixelate (mosaic), and Frosted (blur with a light frosted tint and fine grain).
- **Rounded corners.** A Rounded switch gives blur regions rounded corners.
- **Editable blur regions.** A blur region is an annotation: click inside it to select it, drag it to move it, drag a corner handle to resize it, and press Delete to remove it. Undo and Redo work on blur regions.
- **Remembered settings.** New blur regions use the strength, style and rounded setting you used last. These settings stay on your PC.
- **Baked into output.** Blur is flattened into Copy, Save copy and Print, so the original pixels are not in the saved image. At 100% the region becomes one solid colour.
- **Low strength hint.** Below 30% the options row shows "Low strength: text may still be readable".
- **Help additions.** About & Help describes the Blur tool, and the shortcuts list has a "Blur (Editor)  B" row.

The existing Pixelate tool still works and now uses the same strength and style options. Blur regions saved in older projects keep their earlier look.

### Also included since 1.3.12

- **Print** (1.3.14). Print button and Ctrl+P in the Editor, and Print in the right-click menus.
- **File location** (1.3.15). Right-click in the Library to see the folder where a file is stored, open that folder, or copy the file path.

### Improvements and fixes since 1.3.15

- **New built-in self-test.** A new self-test checks blur regions, styles, strengths, output, undo and redo. This affects testing only.

<a id="whats-new-in-1315"></a>

## 1.3.15 (December 31, 2026)

### Highlights: find where a file is stored

Right-click an image or a recording in the Library to see the folder where it is stored, open that folder with the file selected, or copy the file's full path.

### New

- **Folder shown in the Library menu.** The top of the Library right-click menu shows the folder that contains the file. Long paths are shortened in the middle; hover over the folder to see the full path.
- **Open file location.** Opens File Explorer with the file selected.
- **Copy file path.** Copies the full path of the file to the clipboard.
- **Same actions in Recent captures.** Open file location and Copy file path are also in the Recent captures right-click menu, for both images and recordings.
- **Missing files.** If the file was moved or deleted, the menu shows **File not found** and **Open file location** is disabled.
- **Help additions.** The Library section of About & Help describes the new menu items.

The existing menu items, including **Print…**, are unchanged.

### Improvements and fixes since 1.3.14

- **New built-in self-test.** A new self-test checks the file location menu for images, recordings and missing files. This affects testing only.

<a id="whats-new-in-1314"></a>

## 1.3.14 (December 31, 2026)

> Historical note: since 1.3.17, **Size** is called **Image scaling** and the duplicate Orientation option is removed. For current steps, see [How do I print a capture?](docs/GUIDE.md#how-do-i-print-a-capture).

### Highlights: Print

Print your captures directly from Snipwell, with your annotations, without opening another app. You can see a preview and choose your printer before anything prints.

### New

- **Print button and Ctrl+P in the Editor.** Click the printer icon on the Editor toolbar or press Ctrl+P. The printed page includes every annotation, the same as Copy and Save copy.
- **Print… in the menus.** Right-click an image in Recent captures or the Library and choose **Print…**. This prints the newest saved annotated copy, or the capture itself if there isn't one. The Editor canvas right-click menu also has **Print…**.
- **Windows print dialog with preview.** Choose a printer (your default printer is preselected) and check the preview. Under **Size**, choose **Fit to page** (default) or **Actual size**. An image larger than the page continues on extra pages at Actual size. Under **Orientation**, choose **Auto** (default; landscape for wide images and portrait for tall ones), **Portrait** or **Landscape**. Pages have half-inch margins. If no printer is found, Snipwell tells you, and cancelling leaves your capture unchanged.
- **Print is disabled for recordings.** Video recordings can't be printed, so Print is unavailable for them.
- **Help additions.** About & Help has a new **Print a capture** section, and the shortcuts list now shows **Print (Editor) — Ctrl+P**.

### Improvements and fixes since 1.3.13

- **More reliable built-in self-tests.** The self-tests now check Recent captures ordering, deleted captures in the Recycle Bin and the recording bar more accurately, and the Editor self-test reports a clear error if its test image is missing. These changes affect testing only. A new self-test covers printing.

<a id="whats-new-in-1313"></a>

## 1.3.13 (December 27, 2026)

### Fixed: screen recording

- **Recordings show up in the app.** Screen recordings are saved as MP4 files, and they now appear in Recent captures and the Library, marked as videos. Double-click a recording to open it in your video player.
- **The recording bar shows properly.** While you record, the small bar at the top of the screen shows the timer and the Pause, Stop and Mute buttons without being cut off, including on displays with scaling.
- **The Video option in the mini window** is no longer cut off.
- **Recordings of a still screen keep their full length.** Before, recording a screen that did not change could give a very short video.

<a id="whats-new-in-1312"></a>

## 1.3.12 (December 16, 2026)

### New: UI Spec Sheet, made on your PC
Snipwell can read a capture and turn it into a design-handoff spec sheet. Everything runs on your PC: nothing is uploaded and there is no telemetry. Open it with the **UI Spec** button in the Editor toolbar, or right-click a capture in Recent captures or the Library and choose **UI Spec Sheet...**.

- **Overview:** size, aspect ratio, orientation and the 4px / 8px spacing grid it detects.
- **Colours:** a palette with roles (canvas, card, primary and secondary text, accents, borders), named as W3C Design Tokens (DTCG 2025.10), with hex, RGB and screen area. Click a swatch to copy its hex value.
- **Contrast:** WCAG 2.2 checks (AA and AAA for normal and large text, 3:1 for controls), with a suggested fix for each pair that fails.
- **Type scale:** heading, subheading, body and caption sizes, estimated from on-device text recognition.
- **Layout:** header, sidebar, main content, cards, gaps and padding, plus a list of the text on screen and a UI rules checklist.
- **Save it your way:** **Save .md** writes `<name>.ui-spec.md` next to the capture in one click. The JSON tab saves design tokens (`<name>.ui-spec.tokens.json`), the **Figma** tab saves `<name>.figma-tokens.json` with hex colours and plain pixel numbers for importing variables, and the AI Prompt tab saves a ready-to-paste handoff prompt.

Text recognition can misread very small labels, and font sizes are estimates (about 1 to 2 px).

### New: a modern light look
- The main window has a soft light background with white rounded cards, clearer headings and consistent spacing, with Snipwell teal as the accent.
- The menu on the left shows icons with labels. In a narrow window it becomes tabs along the top, and in a very small window an icon strip.
- The Capture page has a clean status strip, a Quick Capture / Image / Video switch, a larger Capture button and a "More ways to capture" row.

### New: a light mini window that gets out of the way
- The small, fast capture window ("mini window") uses the same light look. Snipwell can start in it (**Start in mini window**).
- It hides before the screen is captured, whether you start from the mini window, the capture shortcut or a preset, and comes back when the capture is saved or cancelled.

### Editor: undo, colours and moving boxes
- **Undo and redo** work like other Windows apps: **Ctrl+Z** removes the last arrow, box or other mark, and **Ctrl+Y** or **Ctrl+Shift+Z** brings it back. There are Undo and Redo buttons too.
- **Colour** is a simple dropdown of preset colours.
- **Move boxes** by dragging their edge. Moves can be undone too.

### Right-click a capture in Recent captures or the Library
Choose **Copy image**, **Delete image** (it goes to the Recycle Bin, so you can restore it), **Change metadata** (edit its tags) or **UI Spec Sheet...**.

### Fixed
- The Editor no longer crashes when it opens some captures.
- Boxes drawn up to the edge of a picture are no longer cut off.
- The Recent captures and Library layouts fit small and large windows.

### Under the hood
The app's code was cleaned up: duplicated helpers were merged, and code that was no longer used was removed. Nothing you use changed.

### Screenshots

![The Snipwell mini window in the light look](docs/images/11-mini-window.png)

<a id="whats-new-in-132"></a>

## 1.3.2 (December 15, 2026)

### Improved: a clear, animated selection outline
When you drag to choose what to capture, the outline is now easy to see on any background. It is a 2-pixel border made of white and black dashes that move around the selection like marching ants, so it stands out on light and dark content alike.

- The dashes keep moving while you drag and after you let go, until the capture is taken.
- The same outline is used when you hover a window to pick it, and when you choose an area for a video recording.
- The outline no longer flickers. Snipwell now redraws only the edges and the crosshair as you move, instead of the whole screen.

### Fixed: copying an edited picture now keeps your arrows and other marks
Copying a capture from the Editor used to copy only the file path, or the original picture without your markup. Now the **Copy** button, **Ctrl+C** and the right-click menu copy the picture exactly as you see it, at full size, with every arrow, shape, text box, highlight, blur, pixelate, numbered step and crop included. Paste it into Paint, Word, Outlook, Teams, a browser or any other app that accepts pictures.

- The Editor toolbar has a new **Copy** button with an icon, and a "Copied to clipboard" message appears when it works. The old file-path copy is now called **Copy path**.
- **Save copy** saves the same full-size picture with all your marks.
- In the **Library**, the new **Copy** button copies the selected capture. If you saved an annotated copy of it, that version is copied.
- If another program is using the clipboard at that moment, Snipwell tries again for about a second before it gives up.
- The automatic copy right after a capture is unchanged: it copies the new, unedited picture when "Copy to clipboard" is on.

<a id="whats-new-in-131"></a>

## 1.3.1 (December 14, 2026)

### Fixed: Snipwell didn't open on some PCs
On some Windows PCs, clicking Snipwell in the Start menu or on the desktop did nothing: the app closed straight away and no window appeared. This affected the version installed with the Windows installer. Snipwell now opens normally, and its protection against loading files from untrusted folders is still in place.

If 1.3.0 never opened for you, install 1.3.1 over it. Your settings and captures are kept.

### New: Snipwell gets out of the way while you capture
When you start a capture, Snipwell now hides its own windows first, so they don't cover what you want to capture and don't show up in the image. They come back when the capture finishes, including when you cancel or press Esc. If the editor is set to open after a capture, it opens as usual.

- It works for every kind of capture: region, window, scrolling, repeat last capture, text grab (OCR) and video, whether you start it from the main window, the mini window, a shortcut key or the tray.
- For video, Snipwell stays hidden until the recording stops.
- Captures that AI assistants take of a screen or an area also leave Snipwell's windows out. Window captures already showed only the chosen window.
- Snipwell waits until its windows are fully gone from the screen before it takes the picture, so no faded outline ends up in the shot.

You can turn this off under **Capture > Hide Snipwell while capturing**. It's on by default.

### Fixed: Start with Windows in the Microsoft Store version
In the Microsoft Store (packaged) version, turning on "Start with Windows" could create a startup entry that doesn't work. That version now leaves startup to Windows: turn Snipwell on or off under **Windows Settings > Apps > Startup**. The installer version still uses the Snipwell setting.

<a id="whats-new-in-130"></a>

## 1.3.0 (14 December 2026)

### Added
- **Agent tools for AI assistants.** `get_capabilities`, `edit_capture` (21 operations including numbered steps, callouts, spotlight, magnify, redaction by text or by kind such as email and card numbers, crop, resize and rotate; boxes can follow on-screen text), `compare_captures`, `sample_colors`, `search_captures`, `update_capture`, `delete_capture` (Recycle Bin only), `export`, `open_in_snipwell` and `copy_to_clipboard`.
- `read_text` can return word boxes, find a phrase, read part of a capture and use a chosen OCR language.
- Structured results with output schemas, stable error codes, and idempotency keys, so a retried request never makes a second file or a second prompt.
- MCP resources (recent captures, capabilities, each capture and its text) and prompts (bug report, how-to guide, UI review).
- **Settings > AI assistants > What assistants may do:** make new files, open captures in Snipwell, copy to the clipboard, recycle captures an assistant made, change my captures. The last three are off by default.
- Group Policy: `AllowCreate`, `AllowOpenInApp`, `AllowClipboardWrite`, `AllowDeleteOwnCaptures`, `AllowModifyUserCaptures`, `AllowedTools` and `DisabledTools` (ADMX updated).

### Changed
- `annotate_capture` is now an alias of `edit_capture`.
- Captures made by an assistant are marked in the Library (auto tag `ai-assistant`); only those can be changed without asking.
- The activity log records the connection, client version, result code, how consent was given, duration and bytes returned.
- Consent prompts explain what each kind of request does (capture, read, change, recycle, clipboard).

### Security
- Snipwell observes and never controls the PC: a build test fails if the connector uses input, focus, UI Automation action, process or network APIs that are not on a short reviewed list.
- Changing or recycling a capture you made asks every time, and so does the clipboard.


### Known limits in 1.3
- Recording for assistants and passive scroll capture are planned for 1.4. Snipwell will never scroll or send input for you.
- `edit_capture` draws text with a basic 5x7 pixel font.
- A consent prompt that times out is reported to the assistant as `CONSENT_DENIED`.
- The capture tools take no name, project or delay. `search_captures` does not search text inside images.
- Releases are not yet code-signed. On PCs that block unsigned programs, use the Store (MSIX) package.

### Documentation
- New guides: [Tools reference](docs/TOOLS-REFERENCE.md), [Security](docs/SECURITY.md), [Administrator guide](docs/ADMIN-GUIDE.md), [Architecture](docs/ARCHITECTURE.md), [Troubleshooting](docs/TROUBLESHOOTING.md), [FAQ](docs/FAQ.md) and [Building](docs/BUILDING.md).

### More from this release

- **A full toolkit for AI agents.** Assistants can add numbered steps, callouts, spotlight and magnify to a capture, put a box around a button just by naming its text, and save the result as a new file.
- **Redact before sharing.** An assistant can black out email addresses, card numbers, phone numbers, keys and URLs it finds, or any text you name.
- **Compare, search and organise.** Spot what changed between two captures; search, tag, pin, rename, export and open captures in Snipwell.
- **You decide what assistants may do.** New switches in Settings > AI assistants. Copying to your clipboard and changing or recycling your own captures are off by default and ask every time. See [Use with AI assistants](README.md#use-with-ai-assistants).
- **Still only looking.** Snipwell never clicks, types or controls other apps, and stays local-only.

<a id="whats-new-in-120"></a>

## 1.2.0 (14 December 2026)

### Added
- **Clean window captures.** When an AI assistant captures a window, Snipwell now uses Windows.Graphics.Capture, so the image shows only that window even if other windows are on top of it. On Windows 11 there is no yellow capture border. If window capture isn't available, Snipwell falls back to the on-screen method and says so in the result.
- **Pick a window by app or "the active window".** `capture_window` accepts `app` (for example `chrome` or `Code.exe`; the front-most window is captured and the other matches are listed) and `target: "active"` (the window you're working in, never Snipwell itself). Exactly one of `window_id`, `title`, `app` or `target` is required.
- **Minimized windows.** Refused with a clear message by default. With `restore: true`, and only after you approve, Snipwell restores the window without switching to it, captures it, and minimizes it again.
- `list_windows` now includes each window's process id and the active window.
- **One-click Connect** in **Settings > AI assistants** for Claude Desktop (including the Store build), Cursor and VS Code, with Disconnect and a "Not installed" state. Snipwell edits only its own "snipwell" entry, keeps every other server, saves a `.bak` copy, and refuses to touch a file it can't read as JSON. **Copy config** gives a snippet for any other local MCP client. Connecting never turns on the AI assistants switch. The same is available from a terminal: `snipwell-mcp --connect|--disconnect|--status|--print-config`.

### Changed
- The activity log records how the window was chosen and how it was captured.
- Snipwell is local-only by decision (December 13, 2026): no network transport will be added to the product.

### More from this release

- **Clean window captures for AI assistants.** A window is captured on its own, even when other windows cover it.
- **"Capture my Chrome window."** Assistants can pick a window by app name, or ask for the window you're working in. Minimized windows can be restored briefly, captured and minimized again, after you approve.
- **Connect in one click.** Settings > AI assistants has Connect and Disconnect for Claude Desktop, Cursor and VS Code, plus **Copy config** for any other local MCP client. See [Use with AI assistants](README.md#use-with-ai-assistants).
- **Still local-only.** No network connection, ever. Every capture still asks you first.

<a id="whats-new-in-110"></a>

## 1.1.0 (13 December 2026)

### Added
- **Use Snipwell from your AI assistant.** New `snipwell-mcp.exe` connector (Model Context Protocol over stdio, no network) lets Claude Desktop, Cursor, VS Code and Claude Code list displays and windows, capture a display, window or area, read text with on-device OCR, list and open recent captures, and annotate captures (arrows, boxes, highlights, text, blur).
- Off by default. **Settings > AI assistants** has the on/off switch, prompt options, a captures-per-minute limit, live "connected" status, copy-ready setup for each assistant, and an activity log viewer.
- Every capture asks first (Allow once, Allow for this session, Deny; denied after 60 seconds). A tray icon shows while an assistant is connected. Assistants can read only the captures folder. Group Policy `DisableAiAssistants` turns it off.
- The Store package adds the `snipwell-mcp.exe` app execution alias.

### Changed
- **The app is now called Snipwell** (it was Krishna Capture). It has a new icon with no letters, installs as `Snipwell.exe`, and shows in the Start menu as Snipwell.
- On first run, Snipwell copies your settings from `%APPDATA%\Krishna Capture` and `%LOCALAPPDATA%\Krishna Capture`, and your captures from `Pictures\Krishna Capture` into the new `Snipwell` folders. The old folders are left untouched.
- The installer upgrades an existing Krishna Capture install in place and keeps your "Start with Windows" setting.

### Fixed
- Blur and Pixelate now hide the pixels under the region on screen and in saved images. They no longer show a see-through teal box.
- Annotations and undo history from the previous capture no longer carry over when a new capture opens.
- The Text tool places an editable text box where you click; typing shows on the image and it is saved with the copy.
- Save copy now includes arrows, shapes, Blur and Pixelate drawn with the markup tools.

## 1.0.0 (13 December 2026)

First public release.

### Added
- Region, window, full-screen and scrolling capture with a frozen-screen overlay, marching-ants border and magnifier.
- Mini window: a compact always-on-top capture window with Image/Video modes, Region/Window/Fullscreen, a delay (off, 3 s, 5 s) and one big Capture/Record/Stop button. It hides itself during captures and can be the start-up window.
- Editor: one compact icon toolbar with an overflow menu, a contextual options row per tool, automatic fit-to-window with centering, Fit and 100% buttons (Ctrl+0, Ctrl+1).
- Screen recording to H.264 MP4 through Media Foundation, with pause, resume and stop hotkeys.
- Copy Text (OCR), colour picker, Screen Draw, Library, skins, app fonts, text sizes and offline voice commands.
- Busy-hotkey detection that picks a free key and tells you once.

### Fixed
- Global hotkeys stopped working after the first capture.
- The capture overlay closed instantly, or was invisible, on some PCs.
- The app froze after a region capture.
- MP4 recordings failed to write.
- The Editor failed to open captures.
- Saved file names such as "-  - 13 Dec 2026 8.28 AM.png". Empty name tokens now collapse cleanly, for example "Snipwell 13 Dec 2026 8.28 AM.png".

### Changed
- The release package ships without debug symbols and debug logging.

### More from this release

- **Use Snipwell from your AI assistant.** Claude Desktop, Cursor, VS Code and Claude Code can capture and read your screen through Snipwell, with a permission prompt for every capture. See [Use with AI assistants](README.md#use-with-ai-assistants).
- **New name: Snipwell** (formerly Krishna Capture), with a new icon. On first run it copies your settings and captures from the old Krishna Capture folders into new Snipwell folders. Nothing is deleted.
- **Blur and Pixelate now work.** They hide the real pixels under the box, on screen and in the saved copy.
- **Clean canvas for every capture.** Annotations and undo history no longer carry over to the next capture.
- **Text tool fixed.** Click, type in the box, and the text is saved with the image.
- **Save copy** now includes arrows, shapes, Blur and Pixelate.
