# Snipwell: User Guide

## Why Snipwell?

AI assistants are great at explaining errors, reviewing designs and walking you through software, but they can't see your screen. Pasting screenshots by hand is slow, cloud screen-sharing assistants send your whole screen away, and Windows' built-in screen capture and the paid capture suites weren't built for assistants at all. Snipwell fills that gap: your assistant can ask for a screenshot of a window, an area or a display, read its text with on-device OCR and mark it up, while you approve every capture, see when an assistant is connected, and keep a log of every request. And it's still a complete capture app for you: annotation, scrolling capture, screen recording and a searchable library, free, fully offline, with no telemetry.

- **Made for AI assistants.** Works with Claude Desktop, Cursor, VS Code (Copilot) and Claude Code through the open Model Context Protocol (MCP).
- **Consent-based.** Off until you turn it on, a prompt before every capture, a visible "connected" icon, and a local activity log.
- **100% offline, with no telemetry.** No account, no uploads, no network connections from Snipwell.
- **Free, and everything in one app.** Capture, markup, scrolling capture, recording, OCR and a searchable library.
- **Captures stay on your PC**, in folders you control.
- **A SHA-256 checksum is published for every release**, so you can check your download.

## What's new in 1.3.18

### Highlights: Original captures kept, safer file handling and a grouped Editor toolbar

This release keeps the original capture safe when you save a project, tightens a few file and launch checks, and gives the Editor toolbar grouped tools.

- **Save project keeps the original.** Saving a project no longer writes over the capture's PNG. The original file stays as it was, and the project is written beside it as a .kcap file.
- **Safer file handling.** ffmpeg, Notepad and Explorer are started by their full path. Images are decoded only up to a size limit. An "open in Snipwell" request from an assistant opens only an image inside the captures folder, and old requests are ignored. Library rename refuses reserved Windows names such as CON, PRN, AUX, NUL, COM1-9 and LPT1-9. Saving into the library stays inside the library folder, even through links.
- **Editor toolbar.** Tools are grouped on soft coloured pills: Edit, Annotate, View and File. Buttons are 36x36. Blur shows an icon and the word "Blur". The active tool has a stronger shade and a 2px underline. Tooltips read "Name (Shortcut)" and open under their button. Undo, Redo and Select stay visible when the window is narrow; other tools move into the "..." menu. Copy stays the only solid teal button.
- **Blur options and zoom.** At 100% strength, Style and Rounded are disabled and the label reads "Solid fill, square corners". "Delete region" is at the far right in red. One zoom readout sits between - and +; click the percentage to return to 100%.
- **Assistants and the Library.** Assistants still open saved Library captures without asking first, as before.


## What's new in 1.3.17

### Highlights: Privacy, honest blur and a cleaner layout

- **Copies stay on this PC.** Every image, text and colour copy from Snipwell is marked so Windows does not sync it to your other devices. Settings adds **Keep captures in clipboard history** (on by default); turning it off also keeps captures out of Win+V clipboard history.
- **Honest blur warning.** A caution bar ("Blur can leave text readable. For private details, use a solid fill.") shows whenever the Blur tool is active or a blur below 100% is selected, with a one-click **Use solid fill** button that sets strength to 100% and turns off Rounded.
- **Project warning.** Saving a project that contains a blurred area asks first ("This project still holds the original image"), defaulting to **Export image**, with **Save project** and **Cancel** options.
- **Private by design.** Help, the Store listing and the privacy policy share one plain statement: Snipwell captures, edits, records and reads text on this PC, with no account and no telemetry.
- **Capture page & Mini window.** Region, Window, Full screen and Scrolling tiles sit above the main Capture button (which follows the tile and shows the shortcut). The tiles share one setting with the Mini window. After capture offers Open editor, Copy and Save to library. The Mini window shows Edit after capture, Copy, Include cursor and Delay with its value.
- **Editor, Callouts & Accent.** Compact toolbar with Undo, Redo and Select pinned first, tooltips with shortcuts, file name and Saved/Unsaved status line, and Esc returning to Select. Callouts grow and wrap to keep text inside. Controls use the theme accent instead of Windows blue.
- **Library, Print, PrtSc & Settings.** Library menu puts Folder, Open file location and Copy file path first and Move to Recycle Bin last, with 7-second undo on removal. Print removes the duplicate Orientation option and renames Size to Image scaling. Settings detects if Windows uses PrtSc for its built-in screen capture and guides you without changing Windows settings, uses plain shortcut wording ("Select a shortcut to change it.") with one Change button per row, and renames Skin to Theme.


## What's new in 1.3.16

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


## What's new in 1.3.15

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


## What's new in 1.3.14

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


## What's new in 1.3.13

### Fixed: screen recording

- **Recordings show up in the app.** Screen recordings are saved as MP4 files, and they now appear in Recent captures and the Library, marked as videos. Double-click a recording to open it in your video player.
- **The recording bar shows properly.** While you record, the small bar at the top of the screen shows the timer and the Pause, Stop and Mute buttons without being cut off, including on displays with scaling.
- **The Video option in the mini window** is no longer cut off.
- **Recordings of a still screen keep their full length.** Before, recording a screen that did not change could give a very short video.


## What's new in 1.3.12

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

## What's new in 1.3.2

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

## What's new in 1.3.1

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

## What's new in 1.3.0

- **A full toolkit for AI agents.** Assistants can add numbered steps, callouts, spotlight and magnify to a capture, put a box around a button just by naming its text, and save the result as a new file.
- **Redact before sharing.** An assistant can black out email addresses, card numbers, phone numbers, keys and URLs it finds, or any text you name.
- **Compare, search and organise.** Spot what changed between two captures; search, tag, pin, rename, export and open captures in Snipwell.
- **You decide what assistants may do.** New switches in Settings > AI assistants. Copying to your clipboard and changing or recycling your own captures are off by default and ask every time. See [17. Use with AI assistants](#17-use-with-ai-assistants).
- **Still only looking.** Snipwell never clicks, types or controls other apps, and stays local-only.

## What's new in 1.2.0

- **Clean window captures for AI assistants.** A window is captured on its own, even when other windows cover it.
- **"Capture my Chrome window."** Assistants can pick a window by app name, or ask for the window you're working in. Minimized windows can be restored briefly, captured and minimized again, after you approve.
- **Connect in one click.** Settings > AI assistants has Connect and Disconnect for Claude Desktop, Cursor and VS Code, plus **Copy config** for any other local MCP client. See [17. Use with AI assistants](#17-use-with-ai-assistants).
- **Still local-only.** No network connection, ever. Every capture still asks you first.

## What's new in 1.1.0

- **Use Snipwell from your AI assistant** with a permission prompt for every capture. See [17. Use with AI assistants](#17-use-with-ai-assistants).
- **New name and icon.** Krishna Capture is now Snipwell. See [Moving from Krishna Capture](#15-moving-from-krishna-capture).
- **Blur and Pixelate work.** They hide the real pixels under the box, on screen and in the saved copy. See [Hide private details](#hide-private-details-blur-and-pixelate).
- **Clean canvas.** Each new capture opens with no old annotations and an empty undo history.
- **Text tool fixed.** Click, type in the box, and the text is saved with the image. See [Add text](#add-text).
- **Save copy** now includes arrows, shapes, Blur and Pixelate.

## Contents

1. [Install and verify](#1-install-and-verify)
2. [First launch](#2-first-launch)
3. [Take a screenshot](#3-take-a-screenshot)
4. [Edit and annotate](#4-edit-and-annotate)
5. [Copy, save and export](#5-copy-save-and-export)
6. [The mini window](#6-the-mini-window)
7. [Record the screen](#7-record-the-screen)
8. [Copy Text (OCR), colour picker and Screen Draw](#8-copy-text-ocr-colour-picker-and-screen-draw)
9. [The Library](#9-the-library)
10. [Keyboard shortcuts](#10-keyboard-shortcuts)
11. [Settings](#11-settings)
12. [Where your files are saved](#12-where-your-files-are-saved)
13. [Uninstall](#13-uninstall)
14. [Privacy](#14-privacy)
15. [Moving from Krishna Capture](#15-moving-from-krishna-capture)
16. [Hands-on practice (10 minutes)](#16-hands-on-practice-10-minutes)
17. [Use with AI assistants](#17-use-with-ai-assistants)

## 1. Install and verify

1. Download `Snipwell-Setup-1.3.18.exe` from the [latest release](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.18/Snipwell-Setup-1.3.18.exe).
2. **Verify it (recommended).** In PowerShell, in the folder you saved it to, run:

   ```powershell
   Get-FileHash .\Snipwell-Setup-1.3.18.exe -Algorithm SHA256
   ```

   The result must be `69b59727f956a0b7ac092cccb1114315360bb8759909e039fe6b2f00b8e17c66`. If it is different, do not run the file.
3. Double-click the installer. The installer is not code-signed yet, so Windows SmartScreen may show **Windows protected your PC**. If the checksum matched, click **More info**, then **Run anyway**.
4. Follow the installer. It does not need administrator rights and installs to `%LOCALAPPDATA%\Programs\Snipwell`. It adds a Start menu shortcut, and offers an optional desktop shortcut.
5. Leave **Launch Snipwell** ticked on the last page, or start it from the Start menu.

If your computer is managed by an organisation, its security policy may block unsigned apps. In that case ask your IT team; do not turn security features off.

The portable version is [Snipwell-1.3.18-win-x64.zip](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.18/Snipwell-1.3.18-win-x64.zip), SHA-256 `5e5634c6467fb70b21c12c4ac9abf52b0104fab7125dfcc8f209f1e66c860ca5`. Snipwell is also available from the [Microsoft Store](https://apps.microsoft.com/detail/9NCD0FTCD9GN). Microsoft Store updates roll out gradually; the GitHub release page always has the latest installer.

## 2. First launch

![Capture page](images/snipwell-1.3.18-capture-page.png)

The main window has an icon bar on the left:

- **Capture**: the home page. It shows your live hotkey, the mode and the status, the capture options and the buttons.
- **Library**: every capture as a thumbnail.
- **Editor**: annotate the current capture.
- **Settings**: shortcuts, appearance, mini window and voice.
- **About & Help** (the ? at the bottom, or F1): help topics, your shortcuts and troubleshooting. **Send feedback** there opens the GitHub issue forms in your browser; the app itself sends nothing.

On first launch a short welcome tip appears. Your hotkeys work while Snipwell is open; closing the window quits Snipwell. To keep it out of the way, use the mini window (**Settings > Start in mini window**).

The **HOTKEY** line shows the key that is really in use. The default Capture key is PrintScreen. If another app already owns a key, Snipwell picks a free one and tells you once.

## 3. Take a screenshot

1. On the **Capture** page choose **Image** (a still screenshot) or **Video** (records the region you select; see [Record the screen](#7-record-the-screen)). Then select a tile: **Region**, **Window**, **Full screen** or **Scrolling**. The tiles share one setting with the Mini window.
2. Optional settings on the page:
   - **Include cursor**: puts the mouse pointer in the shot.
   - **After capture**: choose **Open editor**, **Copy** or **Save to library**.
   - **Delay (seconds)**: a countdown before the overlay appears.
3. Click the main button, which follows the selected tile (for example **Capture region**) and shows the shortcut, or press your Capture hotkey.
4. The overlay freezes the screen. Drag a region, or click a window.
   - **Space** switches between region and window.
   - **Arrow keys** nudge the selection by 1 px (add **Shift** to resize it by 1 px).
   - Hold **Shift** to lock a square, **Ctrl** for 16:9, **Ctrl+Shift** for 4:3 while you drag.
   - **M** shows a magnifier.
   - **Enter** (or releasing the mouse) captures. **Esc** cancels.
5. The capture is saved and Snipwell does what you chose under **After capture**.

Other choices on the Capture page:

- **Repeat last**: captures the same rectangle again.
- **Scrolling** tile: select a region; Snipwell scrolls it and stitches the pages into one tall image. You can also scroll by hand while it samples.
- **Copy Text**: see [Copy Text (OCR)](#8-copy-text-ocr-colour-picker-and-screen-draw).
- **Video**: select **Video** at the top of the page to record.
- **Mini window**: opens the small always-on-top panel.

## 4. Edit and annotate

![Editor toolbar in Snipwell 1.3.18](images/snipwell-1.3.18-editor-wide.png)

The Editor opens your capture fitted to the window and centred. It refits when you resize the window until you zoom yourself.

**Toolbar.** The 36x36 buttons are grouped on soft coloured pills, from left to right:

- **Edit** (teal): **Undo**, **Redo**, **Select**, **Crop** and **Rotate**. Undo, Redo and Select stay visible in a narrow window.
- **Annotate** (violet): **Arrow**, **Line**, **Rectangle**, **Ellipse**, **Step** (numbered stamps), **Highlight**, **Pen**, **Blur** (shown with an icon and its name), **Pixelate**, **Text**, **Callout** and **Tag**.
- **View** (amber): **Bring forward**, **Send backward**, **Group**, **Flatten**, **Gold arrow** and **Teal highlight**.
- **File** (slate-blue): **Markup** (opens the full markup editor window), **Save copy** (annotated PNG next to the original), **Copy** (the only solid teal button), **Print**, **Open folder**, **Reload**, **Save project**, **Copy file path** and **UI spec sheet**.

The active tool has a stronger shade and an underline. Hover over a button to see its name and shortcut, such as **Blur (B)**. When the window is narrow, other buttons move into the **...** menu on the right. **Esc** returns to **Select**. The line above the toolbar shows the file name and **Saved** or **Unsaved changes**.

![Editor in a narrow window](images/snipwell-1.3.18-editor-narrow.png)

**Using the tools**

- **Arrow, Line, Rectangle, Ellipse, Pen, Highlight**: drag on the image.
- **Step**: click the image to place the next numbered stamp (1, 2, 3...).
- **Text and Tag**: click the image to place them, then type (see [Add text](#add-text)).
- **Callout**: a note box with a pointer.
- **Blur and Pixelate** (Blur: **B**): drag a box over what to hide (see [Hide private details](#hide-private-details-blur-and-pixelate)).
- **Crop**: drag the area to keep.
- **Select**: click an item to move it, change it or delete it.

![Editor annotations](images/03-editor-annotations.png)

### Hide private details (Blur and Pixelate)

Use these to hide an email, a card number, a password or a face before you share a capture.

1. Take a capture so it opens in the Editor.
2. Click **Blur** in the Annotate group on the toolbar (or in the **...** menu), or press **B**. You can also click **Pixelate** to start with a mosaic.
3. Drag a box over the text or area to hide, and let go. The area is blurred straight away, and the new region stays selected.
4. Use the options row under the toolbar:
   - **Strength**: a slider from 0% to 100%, shown as a percentage. The default is 60%. At 0% the area is unchanged. At 100% the whole region becomes one solid colour with square corners. **Style** and **Rounded** are disabled, and the label reads **Solid fill, square corners**.
   - **Style**: **Smooth blur** (Gaussian), **Pixelate (mosaic)**, or **Frosted** (blur with a light frosted tint and fine grain).
   - **Rounded**: below 100%, gives the region rounded corners.

   Changes show live on the selected region. Snipwell remembers the last-used strength, style and rounded setting on your PC and uses them for new regions.
5. To change a region, click inside it with the Blur tool or the **Select** tool to select it. Drag it to move it, or drag one of its corner handles to resize it. Press **Delete** or click the red **Delete region** button at the far right of the options row to remove it. **Undo** (Ctrl+Z) and **Redo** (Ctrl+Y) work on blur regions too.
6. Repeat for every item you want to hide.
7. Click **Save copy**, **Copy** or **Print**. The output contains only the blurred pixels, not the original ones.

Blur below 100% can leave text readable, in every style. Whenever the Blur tool is active or a blur below 100% is selected, a caution bar says **Blur can leave text readable. For private details, use a solid fill.** Click **Use solid fill** to set the strength to 100% and turn off Rounded.

![Blur at 60% with the caution bar and Use solid fill](images/snipwell-1.3.18-blur-60.png)

![The same sample with Smooth blur, Pixelate and Frosted](images/snipwell-1.3.18-blur-styles.png)

Rounded corners leave the area outside the rounded shape unchanged. Draw the box a little larger than the text, and open the saved copy once to check that nothing readable is left. The original capture file is never changed, so keep it private or delete it.

### Add text

1. Click **Text** in the Annotate group (or in the **...** menu of a narrow window).
2. Click on the image where the text should start. A text box appears with its text selected.
3. Type your text. It shows on the image as you type.
4. Click an empty part of the image (or press Esc) to finish. Double-click the text at any time to edit it again.
5. Use the options row to change the font, size, bold, italic and colour. Drag the text to move it. Select it and click **Delete** to remove it.
6. Click **Save copy**. The text is saved with the image.

**Tool options.** The slim row under the toolbar shows only what the current tool needs: arrow style (straight or double), colour, stroke width, font, size, bold and italic. When an annotation is selected you can also edit its text or delete it.

**Zoom.** One zoom percentage sits between **−** and **+**. Click the percentage to return to 100% (**Ctrl+1**). **Fit** (**Ctrl+0**) fits the image to the window. Small images are never enlarged past 100% when fitting.

![Zoom readout and Delete region](images/snipwell-1.3.18-zoom-delete.png)

**Undo and redo.** Ctrl+Z and Ctrl+Y (or Ctrl+Shift+Z), or the Undo and Redo buttons. **Colour** is a simple dropdown of preset colours. **Move boxes** by dragging their edge; a move can be undone too. **Flatten** (Ctrl+Alt+F) merges the annotations into the image.

## 5. Copy, save and export

- Captures are saved automatically to `Pictures\Snipwell` when they are taken. Each new capture opens in the Editor with a clean canvas: annotations and undo history from the previous capture are cleared.
- **After capture > Copy** on the Capture page copies each new capture.
- **Save copy** writes the annotated image as a new PNG next to the original, named like `Snipwell 13 Dec 2026 3.14 PM_annotated.png`. It includes your text, arrows, shapes, Blur and Pixelate. The original is not changed.
- **Copy path** copies the file's path. **Open folder** shows it in File Explorer.
- **Save project** (in the File group, or the **...** menu when the window is narrow) never overwrites the original capture. It writes a separate editable `.kcap` file beside it, holding the original image and the annotations. The `.kcap` file is Snipwell's editable project format and is different from the `.kcap.json` tag file. If the project contains a blurred area, Snipwell warns **This project still holds the original image**: choose **Export image** (the default) for a flattened image to share, **Save project** to keep the editable project, or **Cancel** to write nothing. The question is asked once per session for each project.
- **Copy** in the Editor toolbar, **Ctrl+C** and the Editor right-click menu copy the picture as you see it, with all your marks, so you can paste it into other apps.
- **UI spec sheet**: the **UI spec sheet** button in the File group (or the **...** menu) turns the capture into a design spec (see [What's new in 1.3.12](#whats-new-in-1312)).

**Clipboard.** Every image, text and colour copy from Snipwell is marked with Windows clipboard flags (`CanUploadToCloudClipboard` = 0) so Windows won't sync it to your other devices. **Settings > Keep captures in clipboard history** is on by default, so you can paste earlier copies with **Win+V** on this PC. Turn it off to exclude new copies from clipboard history as well, using `CanIncludeInClipboardHistory` = 0 and `ExcludeClipboardContentFromMonitorProcessing`.

**Print.** In the Editor, click **Print** in the File group (or the **...** menu) or press **Ctrl+P**. The printed page includes every annotation, the same as Copy and Save copy. You can also right-click an image in Recent captures or the Library, or right-click the Editor canvas, and choose **Print…**. Recent captures and the Library print the newest saved annotated copy, or the capture itself if there isn't one. In the Windows print dialog, choose a printer and check the preview. Under **Image scaling**, choose **Fit to page** (default) or **Actual size**; a larger image continues on extra pages at Actual size. Set **Orientation** in the same dialog; a wide image starts as landscape. Pages have half-inch margins. Recordings can't be printed.

## 6. The mini window

The mini window is a small, light, always-on-top panel for capturing without the main window.

- Open it with the **Mini window** button on the Capture page. To start with it every time, turn on **Settings > Start in mini window**.
- **Image / Video** switches what the big round button does.
- **Region, Window, Full screen** choose what to capture. Video always records a region.
- **Edit after capture**, **Copy** and **Include cursor** turn those options on or off.
- **Delay** cycles between off, 3 seconds and 5 seconds, and shows its current value.
- The big button reads **Capture** in Image mode and **Record** in Video mode. While recording it turns into **Stop**.
- The top-right buttons open the main window or close the mini window.
- Drag it by its background. It remembers where you left it.

The mini window hides itself while you capture, so it never appears in your shots or recordings.

## 7. Record the screen

1. Choose **Video** on the Capture page (or in the mini window) and click **Record**, or press **Shift+F9**.
2. Drag the area to record.
3. Press **Shift+F9** to pause or resume. Stop with **Shift+F10**, the Stop button in the mini window, or the control bar.

Recordings are H.264 MP4 files made with the Windows media encoder. The control bar and the mini window are never in the video. Microphone and system audio are off by default.

## 8. Copy Text (OCR), colour picker and Screen Draw

- **Copy Text (OCR)**: press **Ctrl+Shift+T** or click **Copy Text**, then drag across the words. The text is recognised on your PC by Windows OCR and copied to the clipboard. If nothing is found, make sure a Windows OCR language is installed for that language.
- **Colour picker** (Ctrl+Shift+E): pick any pixel on screen and copy its hex value.
- **Screen Draw** (Ctrl+Shift+D): draw on top of the desktop before or during a capture or recording.

## 9. The Library

The Library shows every capture, newest first. Search matches names, tags and folders, and you can group by folder or by month. Click a thumbnail to select it, double-click to open it in the Editor, and use **Rename** or **Delete** for the selected file. Right-click a capture in the Library or in Recent captures to choose **Copy image**, **Print…**, **Edit metadata...** (edit its tags), **UI spec sheet...** or **Move to Recycle Bin**. Delete moves the image and its tag file to the Recycle Bin; Undo restores it within 7 seconds. Rename renames both. Library rename refuses reserved Windows names: CON, PRN, AUX, NUL, COM1–COM9 and LPT1–LPT9. Choose another name.

Saving into the Library stays inside the Library folder, even through folder links.

**Find where a file is stored.** Right-click an image or a recording in the Library. The top of the menu shows the folder, for example `C:\Users\<you>\Pictures\Snipwell`; long paths are shortened in the middle, and hovering shows the full path. **Open file location** opens File Explorer with the file selected, and **Copy file path** copies the full path to the clipboard. Both actions are also in the Recent captures right-click menu, for images and recordings. If the file was moved or deleted, the menu shows **File not found** and **Open file location** is disabled.

![Library right-click menu](images/snipwell-1.3.18-file-location.png)

## 10. Keyboard shortcuts

| Action | Default shortcut |
| --- | --- |
| Capture (uses the Capture page mode) | PrintScreen |
| Start, pause or resume recording | Shift+F9 |
| Stop recording | Shift+F10 |
| Hide or show the app | Ctrl+Shift+X |
| Repeat last capture | Ctrl+Shift+R |
| Copy Text (OCR) | Ctrl+Shift+T |
| Colour picker | Ctrl+Shift+E |
| Screen Draw | Ctrl+Shift+D |
| Open Library | Ctrl+Shift+L |
| Voice push-to-talk (when enabled) | Ctrl+Shift+Space |
| Help | F1 |
| Editor: Blur tool | B |
| Editor: fit image / actual size | Ctrl+0 / Ctrl+1 |
| Editor: undo / redo | Ctrl+Z / Ctrl+Y |
| Editor: flatten annotations | Ctrl+Alt+F |
| Editor: Blur | B |
| Editor: delete selected blur region | Delete |
| Editor: Print | Ctrl+P |
| Library: copy file path | Ctrl+Shift+C |
| Overlay: capture / cancel | Enter (or release the mouse) / Esc |
| Overlay: switch region and window | Space |
| Overlay: nudge / resize selection by 1 px | Arrow keys / Shift+Arrow keys |
| Overlay: lock square / 16:9 / 4:3 | Hold Shift / Ctrl / Ctrl+Shift while dragging |
| Overlay: magnifier | M |

If another app already owns a key, Snipwell picks a free one and tells you once. Your live keys always show on the Capture page, in the mini window and in Help.

## 11. Settings

![Settings](images/snipwell-1.3.18-clipboard-settings.png)

- **Appearance**: choose a **Theme** (Modern (Mica), Aurora, Retro, Neon, Paper, Wolf, Polar Bear, Canada or Studio), an **App font** and an **App text size** (Small, Default, Large, Extra large). Your choices are remembered.
- **Start in mini window**: open the mini window instead of the main window at launch.
- **Keep captures in clipboard history**: on by default. Turn it off to keep new copies from Snipwell out of Win+V clipboard history.
- **Shortcuts**: each shortcut has a **Change** button, which opens a dialog with **Suggest available shortcut**, **Restore default**, **Save shortcut** and **Cancel**. **Reset to default shortcuts** restores the defaults. If Windows also uses PrtSc for its built-in screen capture, Settings shows a note with **Open Windows keyboard settings** and **Choose another key**.
- **Voice commands**: off by default. Turn them on to use the offline Windows speech recognizer with a fixed list of phrases. Choose a wake phrase ("Hey Krishna") or push-to-talk (hold Ctrl+Shift+Space). A red dot in the title bar shows while the microphone is listening. Audio is never stored or sent.

Help is in the app too: press **F1** or click the **?** at the bottom of the icon bar.

![About and Help](images/06-about-help.png)

## 12. Where your files are saved

- **Captures**: `Pictures\Snipwell`. Names follow the template `{app} - {title} - {date_long} {time_12h}`, for example `Notepad - notes.txt - 13 Dec 2026 8.28 AM.png`. Parts that are unknown are left out, and when neither the app nor the title is known the name starts with Snipwell, for example `Snipwell 13 Dec 2026 8.28 AM.png`. Captures an assistant asks for are named like `Snipwell AI 2026-12-14 07-22-47 window.png`.
- **Tags**: each capture has a small `.kcap.json` file next to it that stores its tags. Older versions used `.flick.json`, which Snipwell can still read.
- **Projects**: **Save project** writes a separate `.kcap` file beside the original capture.
- **Settings**: `%APPDATA%\Snipwell`.
- **Logs**: `%LOCALAPPDATA%\Snipwell\logs`. They hold technical messages only and are never sent anywhere.

## 13. Uninstall

Open **Settings > Apps > Installed apps**, find **Snipwell**, and choose **Uninstall**. Uninstalling removes the program files. Your captures stay in your Pictures folder until you delete them.

## 14. Privacy

Snipwell is offline. It has no telemetry, analytics, crash upload, account or advertising, and makes no network connections. The only link to the internet is the LinkedIn link on the About page, which opens in your browser only when you click it. See [PRIVACY.md](../PRIVACY.md).

**Clipboard.** Every image, text and colour copy from Snipwell is marked with Windows clipboard flags (`CanUploadToCloudClipboard` = 0) so Windows won't sync it to your other devices. **Settings > Keep captures in clipboard history** is on by default, so you can paste earlier copies with **Win+V** on this PC. Turn it off to exclude new copies from clipboard history as well, using `CanIncludeInClipboardHistory` = 0 and `ExcludeClipboardContentFromMonitorProcessing`.

## 15. Moving from Krishna Capture

Snipwell is the new name of Krishna Capture (version 1.0.0). To upgrade:

1. Run the new installer. It upgrades an old Krishna Capture install in place, replaces its Start menu and desktop shortcuts, and keeps your "Start with Windows" choice.
2. Start Snipwell. On first run it copies your settings from `%APPDATA%\Krishna Capture`, your logs and history from `%LOCALAPPDATA%\Krishna Capture`, and your captures from `Pictures\Krishna Capture` into new `Snipwell` folders.
3. Nothing is deleted. The old folders stay where they are. Once you have checked that your captures are in `Pictures\Snipwell`, you can delete the old folder yourself.

If you chose your own capture folder in Settings, Snipwell keeps using it. The [1.0.0 release notes](https://github.com/KrishnaDistributedcomputing/snipwell/releases/tag/v1.0.0) stay on the releases page, but the old 1.0.0 installer is no longer offered; use the current 1.3.18 installer.

## 16. Hands-on practice (10 minutes)

Work through this once to learn every main feature. You only need a window with some text on it (a Notepad window with made-up text is perfect).

1. **Capture a region.** Press your Capture hotkey. Drag over the Notepad text and let go. The capture opens in the Editor.
2. **Add an arrow.** Click **Arrow**, then drag from empty space toward a word.
3. **Highlight.** Click **Highlight** and drag across a line of text.
4. **Add text.** Click **Text**, click an empty spot, type "Look here", and click away to finish.
5. **Number a step.** Click **Step** and click the image twice to place 1 and 2.
6. **Hide something.** Type a made-up number such as 1234 5678 in Notepad and capture again. Click **Pixelate** and drag over the number. Try **Blur** on a second line, then click **Use solid fill** to cover it completely.
7. **Undo and redo.** Press Ctrl+Z to remove the last mark and Ctrl+Y to bring it back.
8. **Save.** Click **Save copy**, then **Open folder**. Open the `_annotated.png` file and check your marks and the hidden text.
9. **Start a new capture.** Take another capture. It opens with a clean canvas, with none of the earlier marks.
10. **Record.** Click **Video**, then **Record** (or press Shift+F9), drag a region, wait a few seconds, then press Shift+F10 to stop. Find the MP4 in `Pictures\Snipwell`.
11. **Copy Text (OCR).** Press Ctrl+Shift+T and drag across some words. Paste into Notepad to see the text.
12. **Find it again.** Open the **Library**, search for a word from the file name, and double-click a thumbnail to reopen it.

## 17. Use with AI assistants

Snipwell is the screenshot tool your AI assistant can use. Claude Desktop, Cursor, VS Code (GitHub Copilot Chat in Agent mode) and Claude Code can ask Snipwell to capture your screen, a window or an area, read the text in it, and mark it up, so you can say things like *"screenshot the VS Code window and tell me why the build failed"* or *"capture the dashboard, box the number that dropped and blur the customer names"*.

**How it works:**

```mermaid
flowchart LR
    subgraph Agent["AI assistant (Claude Desktop, Cursor, VS Code)"]
        LLM[Assistant] --> Client[MCP client]
    end
    Client <-->|"stdio, local only, no network"| MCP
    subgraph PC["Your Windows PC"]
        MCP["snipwell-mcp.exe (headless)"]
        MCP --> Guard["Safety layer: off by default, IT policy check, rate limits"]
        Guard --> Consent{"Consent prompt: allow once, allow for session, or deny"}
        Consent -->|allowed| Core["Snipwell core: capture, OCR, annotate"]
        Core --> Screen[(Screens and windows)]
        Core --> Lib[(Captures folder, sandboxed)]
        MCP --> Audit[(Local activity log)]
        MCP --> Tray[Tray icon while connected]
        App["Snipwell app: Settings, AI assistants"] -.->|turns on and off| Guard
    end
```

**You stay in control:**

- **Off until you turn it on** in **Settings > AI assistants**.
- **Every capture asks you first.** A Snipwell prompt says which assistant wants what. Choose **Allow once**, **Allow for this session** (until the assistant disconnects), or **Deny**. Unanswered prompts are denied after 60 seconds.
- **You can see when an assistant is connected.** A Snipwell icon appears in the notification area. Right-click it to revoke session permissions, open the activity log, or disconnect the assistant.
- **Everything is logged on your PC.** **Settings > AI assistants > View activity log** lists every request and whether it was allowed.
- **Offline.** The connector is a small local program (`snipwell-mcp.exe`) that the assistant starts on your PC. It opens no network port and Snipwell never uploads anything. Snipwell is local-only by design and will never add a network connection. An image goes only to the assistant that asked for it, after you approve, and that assistant's own privacy terms then apply.
- **Only your captures folder.** Assistants can read saved captures in your Snipwell folder and nowhere else.

| ![Settings > AI assistants](images/07-ai-assistants.png) | ![Consent prompt](images/08-consent-prompt.png) |

![Connect buttons for Claude Desktop, Cursor and VS Code](images/10-ai-connect.png)

More examples (prompts to try, tool calls with sample results, manual config, policy and error messages): [EXAMPLES.md](EXAMPLES.md).
|---|---|
| **Settings > AI assistants**: turn access on, choose how prompts work, and copy the setup for your assistant. | **The consent prompt**: every capture asks first. Allow once, allow for this session, or deny. |
| ![Activity log](images/09-activity-log.png) | |
| **Activity log**: every request, and whether it was allowed, denied or refused. | |

**Set it up (about a minute):**

1. Open Snipwell, go to **Settings > AI assistants**, and turn on **Let AI assistants use Snipwell**.
2. Next to **Claude Desktop**, **Cursor** or **VS Code**, click **Connect**. Snipwell adds itself to that assistant's settings file on this PC, keeps everything else in it, and saves the old file as `.bak`. Assistants that aren't installed show **Not installed**. **Disconnect** removes only Snipwell.
3. Restart the assistant, ask it to take a screenshot, and approve the Snipwell prompt.

Connecting doesn't turn on the switch in step 1, and captures only work while it's on. For any other local MCP client, including ones that run a local AI model, click **Copy config** and paste the snippet into that client's MCP settings. For Claude Code, click **Copy Claude Code command** and run it in a terminal. You can also do this from a terminal: `snipwell-mcp --connect cursor` (or `claude`, `vscode`), `--disconnect`, `--status` and `--print-config`.

If Snipwell can't change a settings file (for example one that contains comments), it leaves the file alone and tells you; use **Copy config** instead. With the Microsoft Store version, open Claude Desktop or VS Code once before clicking Connect so their settings file exists.

If you prefer to edit the config yourself, the command is `snipwell-mcp.exe` for the Microsoft Store version, or `%LOCALAPPDATA%\Programs\Snipwell\snipwell-mcp.exe` for the installer version. For example, Claude Desktop:

```json
{ "mcpServers": { "snipwell": { "command": "C:\\Users\\you\\AppData\\Local\\Programs\\Snipwell\\snipwell-mcp.exe" } } }
```

**What an assistant can do:** list displays and windows, capture a display, a window or an area, read text with on-device OCR (including where each word is, or where a phrase appears), search, list and open your captures, and make new files from them: marked-up copies with arrows, boxes, numbered steps, callouts, spotlight, magnify, blur and redaction (it can black out email addresses, card numbers and similar text it finds), crops, resized copies and JPG or PNG exports. It can also compare two captures and point out what changed, and read colours. Marked-up copies are always new files; the original is never changed. An assistant can pick a window by its app (for example *"capture my Chrome window"*), by title, or as *"the window I'm working in"*. Window captures show only that window, even when other windows are on top of it. A minimized window is captured only if the assistant asks Snipwell to restore it; Snipwell restores it without switching to it, captures it after you approve, and minimizes it again.

**Snipwell only looks; it never takes control.** An assistant can't click, type, scroll or control any app through Snipwell, can't record video, can't change Snipwell's settings, and can't read files outside your captures folder.

**What assistants may do** (Settings > AI assistants):

- **Make new files from captures** (on): marked-up copies, exports and comparisons, saved in your captures folder and marked as made by an assistant.
- **Open a capture in Snipwell** (on): the assistant can ask Snipwell to show a capture in the editor or the Library.
- **Copy to my clipboard** (off): when on, Snipwell asks you every time.
- **Move captures an assistant made to the Recycle Bin** (off): when on, Snipwell asks you first.
- **Rename, tag or recycle my own captures** (off): when on, Snipwell asks you every time. Nothing is ever permanently deleted; files go to the Recycle Bin.

Organisations can block the feature with the Group Policy value `DisableAiAssistants = 1` (REG_DWORD) under `HKLM\SOFTWARE\Policies\Flick` (the key in the shipped Group Policy template) or `HKLM\SOFTWARE\Policies\Snipwell`. The same values under HKCU work too. From 1.3, each switch above can also be set by policy (`AllowCreate`, `AllowOpenInApp`, `AllowClipboardWrite`, `AllowDeleteOwnCaptures`, `AllowModifyUserCaptures`), and `AllowedTools` or `DisabledTools` can limit the tools assistants see.

### Try it (5 minutes)

1. Turn on **Settings > AI assistants > Let AI assistants use Snipwell**.
2. Click **Connect** next to your assistant and restart the assistant.
3. Ask: *"Use Snipwell to list my windows."* No prompt appears, because listing doesn't capture anything.
4. Ask: *"Capture my Notepad window and read the text in it."* (Put another window partly over Notepad first: the capture still shows only Notepad.) The Snipwell prompt appears. Click **Allow once**. The assistant gets the image and text, and the capture appears in your Library.
5. Ask: *"Draw a red box around the first line and blur the last line."* The assistant saves an annotated copy.
6. Ask for another capture and click **Deny**. The assistant is told you declined.
7. Open **Settings > AI assistants > View activity log** and check that all of the above is listed.
8. Minimize Notepad and ask: *"Restore my Notepad window briefly and capture it."* Approve the prompt. Notepad flashes back, is captured, and is minimized again.
9. Right-click the Snipwell icon in the notification area and choose **Disconnect assistant**.
