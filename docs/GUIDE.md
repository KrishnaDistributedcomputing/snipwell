# Snipwell: User Guide

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

This guide describes the current features of Snipwell 1.3.19. For earlier changes, see the [changelog](../CHANGELOG.md).

## Contents

- [1. How do I install and verify Snipwell?](#1-how-do-i-install-and-verify-snipwell)
- [2. What happens when I start Snipwell for the first time?](#2-what-happens-when-i-start-snipwell-for-the-first-time)
- [3. How do I take a screenshot?](#3-how-do-i-take-a-screenshot)
- [4. How do I edit and annotate a capture?](#4-how-do-i-edit-and-annotate-a-capture)
- [5. How do I copy, save, export or print a capture?](#5-how-do-i-copy-save-export-or-print-a-capture)
- [6. How do I use the Mini window?](#6-how-do-i-use-the-mini-window)
- [7. How do I record the screen?](#7-how-do-i-record-the-screen)
- [8. How do I copy text, pick a colour or draw on the screen?](#8-how-do-i-copy-text-pick-a-colour-or-draw-on-the-screen)
- [9. How do I find and manage captures in the Library?](#9-how-do-i-find-and-manage-captures-in-the-library)
- [10. What are the default keyboard shortcuts?](#10-what-are-the-default-keyboard-shortcuts)
- [11. How do I change Snipwell settings?](#11-how-do-i-change-snipwell-settings)
- [12. Where does Snipwell save my files?](#12-where-does-snipwell-save-my-files)
- [13. How do I uninstall Snipwell?](#13-how-do-i-uninstall-snipwell)
- [14. Does Snipwell send my data anywhere?](#14-does-snipwell-send-my-data-anywhere)
- [15. How do I upgrade from Krishna Capture?](#15-how-do-i-upgrade-from-krishna-capture)
- [16. How can I practise using Snipwell?](#16-how-can-i-practise-using-snipwell)
- [17. How do I connect an AI assistant?](#17-how-do-i-connect-an-ai-assistant)
- [18. What are the default settings?](#18-what-are-the-default-settings)

<a id="1-install-and-verify"></a>

## 1. How do I install and verify Snipwell?

Download and run the Snipwell installer from GitHub; optionally verify its SHA-256 checksum first.

1. Download `Snipwell-Setup-1.3.19.exe` from the [latest release](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.19/Snipwell-Setup-1.3.19.exe).
2. **Verify it (recommended).** In PowerShell, in the folder you saved it to, run:

   ```powershell
   Get-FileHash .\Snipwell-Setup-1.3.19.exe -Algorithm SHA256
   ```

   The result must be `84a04fbbf695f36103a6e2cdb0604c5d331f1ba30ef2f0483dbaf8daafbd69e0`. If it is different, do not run the file.
3. Double-click the installer. The installer is not code-signed yet, so Windows SmartScreen may show **Windows protected your PC**. If the checksum matched, click **More info**, then **Run anyway**.
4. Follow the installer. It does not need administrator rights and installs to `%LOCALAPPDATA%\Programs\Snipwell`. It adds a Start menu shortcut, and offers an optional desktop shortcut.
5. Leave **Launch Snipwell** ticked on the last page, or start it from the Start menu.

If your computer is managed by an organisation, its security policy may block unsigned apps. In that case ask your IT team; do not turn security features off.

The portable version is [Snipwell-1.3.19-win-x64.zip](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.19/Snipwell-1.3.19-win-x64.zip), SHA-256 `3cf1e1ffe78d2d441bd722af5b7165a9c55c5e4b757505f889d3e36b0d373c1a`. Snipwell is also available from the [Microsoft Store](https://apps.microsoft.com/detail/9NCD0FTCD9GN). Microsoft Store updates roll out gradually; the GitHub release page always has the latest installer.

<a id="2-first-launch"></a>

## 2. What happens when I start Snipwell for the first time?

Snipwell opens its main window on the Capture page and shows a short welcome tip.

![Capture page](images/snipwell-1.3.18-capture-page.png)

The main window has an icon bar on the left:

- **Capture**: the home page. It shows your live hotkey, the mode and the status, the capture options and the buttons.
- **Library**: every capture as a thumbnail.
- **Editor**: annotate the current capture.
- **Settings**: shortcuts, appearance, mini window and voice.
- **About & Help** (the ? at the bottom, or F1): help topics, your shortcuts and troubleshooting. **Send feedback** there opens the GitHub issue forms in your browser; the app itself sends nothing.

On first launch a short welcome tip appears. Your hotkeys work while Snipwell is open; closing the window quits Snipwell. To keep it out of the way, use the mini window (**Settings > Start in mini window**).

The **HOTKEY** line shows the key that is really in use. The default Capture key is PrintScreen. If another app already owns a key, Snipwell picks a free one and tells you once.

<a id="3-take-a-screenshot"></a>

## 3. How do I take a screenshot?

Press your Capture hotkey (PrintScreen by default), or use the Capture page, then select a region or a window.

1. On the **Capture** page choose **Image** (a still screenshot) or **Video** (records the region you select; see [Record the screen](#7-how-do-i-record-the-screen)). Then select a tile: **Region**, **Window**, **Full screen** or **Scrolling**. The tiles share one setting with the Mini window.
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
- **Copy Text**: see [Copy Text (OCR)](#8-how-do-i-copy-text-pick-a-colour-or-draw-on-the-screen).
- **Video**: select **Video** at the top of the page to record.
- **Mini window**: opens the small always-on-top panel.

<a id="4-edit-and-annotate"></a>

## 4. How do I edit and annotate a capture?

Open a capture in the Editor and choose a tool from the Annotate or Edit group of its toolbar.

![Editor toolbar in Snipwell 1.3.18](images/snipwell-1.3.18-editor-wide.png)

The Editor opens your capture fitted to the window and centred. It refits when you resize the window until you zoom yourself.

**Using the tools**

- **Arrow, Line, Rectangle, Ellipse, Pen, Highlight**: drag on the image.
- **Step**: click the image to place the next numbered stamp (1, 2, 3...).
- **Text and Tag**: click the image to place them, then type (see [Add text](#add-text)).
- **Callout**: a note box with a pointer.
- **Blur and Pixelate** (Blur: **B**): drag a box over what to hide (see [Hide private details](#hide-private-details-blur-and-pixelate)).
- **Crop**: drag the area to keep.
- **Select**: click an item to move it, change it or delete it.

![Editor annotations](images/03-editor-annotations.png)

### What do the Editor toolbar, tool options and zoom controls do?

The Editor toolbar groups every tool on four coloured pills: **Edit** (teal), **Annotate** (violet), **View** (amber) and **File** (slate-blue).

The 36x36 buttons appear from left to right:

- **Edit** (teal): **Undo**, **Redo**, **Select**, **Crop** and **Rotate**. Undo, Redo and Select stay visible in a narrow window.
- **Annotate** (violet): **Arrow**, **Line**, **Rectangle**, **Ellipse**, **Step** (numbered stamps), **Highlight**, **Pen**, **Blur** (shown with an icon and its name), **Pixelate**, **Text**, **Callout** and **Tag**.
- **View** (amber): **Bring forward**, **Send backward**, **Group**, **Flatten**, **Gold arrow** and **Teal highlight**.
- **File** (slate-blue): **Markup** (opens the full markup editor window), **Save copy** (annotated PNG next to the original), **Copy** (the only solid teal button), **Print**, **Open folder**, **Reload**, **Save project**, **Copy file path** and **UI spec sheet**.

The active tool has a stronger shade and an underline. Hover over a button to see its name and shortcut, such as **Blur (B)**. When the window is narrow, **Undo**, **Redo** and **Select** stay visible, and other buttons move into the **...** menu on the right. **Esc** returns to **Select**. The line above the toolbar shows the file name and **Saved** or **Unsaved changes**.

![Editor in a narrow window](images/snipwell-1.3.18-editor-narrow.png)

**Tool options.** The slim row under the toolbar shows only what the current tool needs: arrow style (straight or double), colour, stroke width, font, size, bold and italic. When an annotation is selected you can also edit its text or delete it.

**Zoom.** One zoom percentage sits between **−** and **+**. Click the percentage to return to 100% (**Ctrl+1**). **Fit** (**Ctrl+0**) fits the image to the window. Small images are never enlarged past 100% when fitting.

![Zoom readout and Delete region](images/snipwell-1.3.18-zoom-delete.png)

**Undo and redo.** Ctrl+Z and Ctrl+Y (or Ctrl+Shift+Z), or the Undo and Redo buttons. **Colour** is a simple dropdown of preset colours. **Move boxes** by dragging their edge; a move can be undone too. **Flatten** (Ctrl+Alt+F) merges the annotations into the image.

<a id="how-do-i-hide-private-details-with-blur-or-pixelate"></a>
<a id="hide-private-details-blur-and-pixelate"></a>

### How do I hide private details with Blur or Pixelate?

Use the **Blur** tool (**B**) at 100% strength, or click **Use solid fill**, to cover private details completely before sharing.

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

<a id="how-do-i-add-text"></a>
<a id="add-text"></a>

### How do I add text?

Choose **Text** in the Editor and click where the text should start, then type.

1. Click **Text** in the Annotate group (or in the **...** menu of a narrow window).
2. Click on the image where the text should start. A text box appears with its text selected.
3. Type your text. It shows on the image as you type.
4. Click an empty part of the image (or press Esc) to finish. Double-click the text at any time to edit it again.
5. Use the options row to change the font, size, bold, italic and colour. Drag the text to move it. Select it and click **Delete** to remove it.
6. Click **Save copy**. The text is saved with the image.

<a id="5-copy-save-and-export"></a>

## 5. How do I copy, save, export or print a capture?

Snipwell saves captures automatically; use **Copy** to put the annotated image on the clipboard, **Save copy** to write a new PNG, or **Save project** to keep an editable version.

- Captures are saved automatically to `Pictures\Snipwell` when they are taken. Each new capture opens in the Editor with a clean canvas: annotations and undo history from the previous capture are cleared.
- **After capture > Copy** on the Capture page copies each new capture.
- **Save copy** writes the annotated image as a new PNG next to the original, named like `Snipwell 13 Dec 2026 3.14 PM_annotated.png`. It includes your text, arrows, shapes, Blur and Pixelate. The original is not changed.
- **Copy file path** copies the file's path. **Open folder** shows it in File Explorer.
- **Save project** (in the File group, or the **...** menu when the window is narrow) never overwrites the original capture. It writes a separate editable `.kcap` file beside it, holding the original image and the annotations. The `.kcap` file is Snipwell's editable project format and is different from the `.kcap.json` tag file. If the project contains a blurred area, Snipwell warns **This project still holds the original image**: choose **Export image** (the default) for a flattened image to share, **Save project** to keep the editable project, or **Cancel** to write nothing. The question is asked once per session for each project.
- **Copy** in the Editor toolbar, **Ctrl+C** and the Editor right-click menu copy the picture as you see it, with all your marks, so you can paste it into other apps.
- **UI spec sheet**: the **UI spec sheet** button in the File group (or the **...** menu) turns the capture into a design spec: colours, contrast, text sizes and layout, which you can save as Markdown, design tokens (JSON), Figma tokens or an AI handoff prompt.

**Clipboard.** Every image, text and colour copy from Snipwell is marked with Windows clipboard flags (`CanUploadToCloudClipboard` = 0) so Windows won't sync it to your other devices. **Settings > Keep captures in clipboard history** is on by default, so you can paste earlier copies with **Win+V** on this PC. Turn it off to exclude new copies from clipboard history as well, using `CanIncludeInClipboardHistory` = 0 and `ExcludeClipboardContentFromMonitorProcessing`.

### How do I print a capture?

Open the image in the Editor and click **Print** in the File group (or the **...** menu), or press **Ctrl+P**.

1. Click **Print** in the Editor or press **Ctrl+P**. Alternatively, right-click an image in Recent captures or the Library, or right-click the Editor canvas, and choose **Print…**. Recent captures and the Library print the newest saved annotated copy, or the capture itself if there isn't one.
2. In the Windows print dialog, choose a printer and check the preview. The printed page includes every annotation, the same as Copy and Save copy.
3. Under **Image scaling**, choose **Fit to page** (default) or **Actual size**. At Actual size, a larger image continues on extra pages.
4. Set **Orientation** in the same dialog; a wide image starts as landscape. Pages have half-inch margins.
5. Confirm to print, or close the dialog to cancel.

Recordings can't be printed.

<a id="6-the-mini-window"></a>

## 6. How do I use the Mini window?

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

<a id="7-record-the-screen"></a>

## 7. How do I record the screen?

Choose **Video** and click **Record**, or press **Shift+F9**, to record a selected area as an MP4 file.

1. Choose **Video** on the Capture page (or in the mini window) and click **Record**, or press **Shift+F9**.
2. Drag the area to record.
3. Press **Shift+F9** to pause or resume. Stop with **Shift+F10**, the Stop button in the mini window, or the control bar.

Recordings are H.264 MP4 files made with the Windows media encoder. The control bar and the mini window are never in the video. Microphone and system audio are off by default.

<a id="8-copy-text-ocr-colour-picker-and-screen-draw"></a>

## 8. How do I copy text, pick a colour or draw on the screen?

Use **Ctrl+Shift+T** to copy text from the screen, **Ctrl+Shift+E** to pick a colour, and **Ctrl+Shift+D** to draw on the screen.

- **Copy Text (OCR)**: press **Ctrl+Shift+T** or click **Copy Text**, then drag across the words. The text is recognised on your PC by Windows OCR and copied to the clipboard. If nothing is found, make sure a Windows OCR language is installed for that language.
- **Colour picker** (Ctrl+Shift+E): pick any pixel on screen and copy its hex value.
- **Screen Draw** (Ctrl+Shift+D): draw on top of the desktop before or during a capture or recording.

<a id="9-the-library"></a>

## 9. How do I find and manage captures in the Library?

The Library shows every capture, newest first. Search matches names, tags and folders, and you can group by folder or by month. Click a thumbnail to select it, double-click to open it in the Editor, and use **Rename** or **Delete** for the selected file. Right-click a capture in the Library or in Recent captures to choose **Copy image**, **Print…**, **Edit metadata...** (edit its tags), **UI spec sheet...** or **Move to Recycle Bin**. Delete moves the image and its tag file to the Recycle Bin; Undo restores it within 7 seconds. Rename renames both. Library rename refuses reserved Windows names: CON, PRN, AUX, NUL, COM1–COM9 and LPT1–LPT9. Choose another name.

Saving into the Library stays inside the Library folder, even through folder links.

**Find where a file is stored.** Right-click an image or a recording in the Library. The top of the menu shows the folder, for example `C:\Users\<you>\Pictures\Snipwell`; long paths are shortened in the middle, and hovering shows the full path. **Open file location** opens File Explorer with the file selected, and **Copy file path** copies the full path to the clipboard. Both actions are also in the Recent captures right-click menu, for images and recordings. If the file was moved or deleted, the menu shows **File not found** and **Open file location** is disabled.

![Library right-click menu](images/snipwell-1.3.18-file-location.png)

<a id="10-keyboard-shortcuts"></a>

## 10. What are the default keyboard shortcuts?

The default Capture shortcut is PrintScreen, and the table below lists every default shortcut; change them under **Settings > Shortcuts**.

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

<a id="11-settings"></a>

## 11. How do I change Snipwell settings?

Open **Settings** from the icon bar to change appearance, startup, clipboard history, shortcuts and voice commands.

![Settings](images/snipwell-1.3.18-clipboard-settings.png)

- **Appearance**: choose a **Theme** (Modern (Mica), Aurora, Retro, Neon, Paper, Wolf, Polar Bear, Canada or Studio), an **App font** and an **App text size** (Small, Default, Large, Extra large). Your choices are remembered.
- **Start in mini window**: open the mini window instead of the main window at launch.
- **Keep captures in clipboard history**: on by default. Turn it off to keep new copies from Snipwell out of Win+V clipboard history.
- **Shortcuts**: each shortcut has a **Change** button, which opens a dialog with **Suggest available shortcut**, **Restore default**, **Save shortcut** and **Cancel**. **Reset to default shortcuts** restores the defaults. If Windows also uses PrtSc for its built-in screen capture, Settings shows a note with **Open Windows keyboard settings** and **Choose another key**.
- **Voice commands**: off by default. Turn them on to use the offline Windows speech recognizer with a fixed list of phrases. Choose a wake phrase ("Hey Krishna") or push-to-talk (hold Ctrl+Shift+Space). A red dot in the title bar shows while the microphone is listening. Audio is never stored or sent.

Help is in the app too: press **F1** or click the **?** at the bottom of the icon bar.

![About and Help](images/06-about-help.png)

<a id="12-where-your-files-are-saved"></a>

## 12. Where does Snipwell save my files?

By default, Snipwell saves your captures in `Pictures\Snipwell`, and puts project and tag files beside each capture.

- **Captures**: `Pictures\Snipwell`. Names follow the template `{app} - {title} - {date_long} {time_12h}`, for example `Notepad - notes.txt - 13 Dec 2026 8.28 AM.png`. Parts that are unknown are left out, and when neither the app nor the title is known the name starts with Snipwell, for example `Snipwell 13 Dec 2026 8.28 AM.png`. Captures an assistant asks for are named like `Snipwell AI 2026-12-14 07-22-47 window.png`.
- **Tags**: each capture has a small `.kcap.json` file next to it that stores its tags. Older versions used `.flick.json`, which Snipwell can still read.
- **Projects**: **Save project** writes a separate `.kcap` file beside the original capture.
- **Settings**: `%APPDATA%\Snipwell`.
- **Logs**: `%LOCALAPPDATA%\Snipwell\logs`. They hold technical messages only and are never sent anywhere.

<a id="13-uninstall"></a>

## 13. How do I uninstall Snipwell?

Uninstall Snipwell from the installed apps in Windows Settings; your captures remain on your PC.

Open **Settings > Apps > Installed apps**, find **Snipwell**, and choose **Uninstall**. Uninstalling removes the program files. Your captures stay in your Pictures folder until you delete them.

<a id="14-privacy"></a>

## 14. Does Snipwell send my data anywhere?

No, Snipwell itself sends no data: it is offline and has no telemetry.

Snipwell is offline. It has no telemetry, analytics, crash upload, account or advertising, and makes no network connections. The only link to the internet is the LinkedIn link on the About page, which opens in your browser only when you click it. See [PRIVACY.md](../PRIVACY.md).

**Clipboard.** Every image, text and colour copy from Snipwell is marked with Windows clipboard flags (`CanUploadToCloudClipboard` = 0) so Windows won't sync it to your other devices. **Settings > Keep captures in clipboard history** is on by default, so you can paste earlier copies with **Win+V** on this PC. Turn it off to exclude new copies from clipboard history as well, using `CanIncludeInClipboardHistory` = 0 and `ExcludeClipboardContentFromMonitorProcessing`.

<a id="15-moving-from-krishna-capture"></a>

## 15. How do I upgrade from Krishna Capture?

Snipwell is the new name of Krishna Capture (version 1.0.0). To upgrade:

1. Run the new installer. It upgrades an old Krishna Capture install in place, replaces its Start menu and desktop shortcuts, and keeps your "Start with Windows" choice.
2. Start Snipwell. On first run it copies your settings from `%APPDATA%\Krishna Capture`, your logs and history from `%LOCALAPPDATA%\Krishna Capture`, and your captures from `Pictures\Krishna Capture` into new `Snipwell` folders.
3. Nothing is deleted. The old folders stay where they are. Once you have checked that your captures are in `Pictures\Snipwell`, you can delete the old folder yourself.

If you chose your own capture folder in Settings, Snipwell keeps using it. The [1.0.0 release notes](https://github.com/KrishnaDistributedcomputing/snipwell/releases/tag/v1.0.0) stay on the releases page, but the old 1.0.0 installer is no longer offered; use the current 1.3.19 installer.

<a id="16-hands-on-practice-10-minutes"></a>

## 16. How can I practise using Snipwell?

Work through this 10-minute exercise to learn every main feature.

You only need a window with some made-up text on it.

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

<a id="17-use-with-ai-assistants"></a>

## 17. How do I connect an AI assistant?

Turn on AI assistants in **Settings > AI assistants**, then connect your assistant; every capture still asks for your permission.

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

<a id="try-it-5-minutes"></a>

### How can I try the AI assistant connection?

Turn on assistant access, connect your assistant and complete this five-minute exercise.

1. Turn on **Settings > AI assistants > Let AI assistants use Snipwell**.
2. Click **Connect** next to your assistant and restart the assistant.
3. Ask: *"Use Snipwell to list my windows."* No prompt appears, because listing doesn't capture anything.
4. Ask: *"Capture my Notepad window and read the text in it."* (Put another window partly over Notepad first: the capture still shows only Notepad.) The Snipwell prompt appears. Click **Allow once**. The assistant gets the image and text, and the capture appears in your Library.
5. Ask: *"Draw a red box around the first line and blur the last line."* The assistant saves an annotated copy.
6. Ask for another capture and click **Deny**. The assistant is told you declined.
7. Open **Settings > AI assistants > View activity log** and check that all of the above is listed.
8. Minimize Notepad and ask: *"Restore my Notepad window briefly and capture it."* Approve the prompt. Notepad flashes back, is captured, and is minimized again.
9. Right-click the Snipwell icon in the notification area and choose **Disconnect assistant**.

## 18. What are the default settings?

These are Snipwell's default settings when you first install it.

| Feature | Default | Details |
| --- | --- | --- |
| Capture shortcut | PrintScreen | If another app owns the key, Snipwell picks a free one and tells you once |
| Capture location | `Pictures\Snipwell` | You can choose your own capture folder in Settings |
| Capture tile | Region | Shared by the Capture page and the Mini window |
| Open editor after capture | On | Change under **After capture** on the Capture page |
| Save to library | On | Turn off to keep the capture only in the Editor or on the clipboard |
| Blur | 60%, Smooth blur, square corners | Use 100% or **Use solid fill** for private details; Snipwell remembers the last-used blur options |
| Editor text | Size 24, no bold or italic | Change in the text tool options |
| Clipboard history | On | **Settings > Keep captures in clipboard history**; copies are never marked for syncing to other devices |
| Print image scaling | Fit to page | Choose **Actual size** under **Image scaling** in the Windows print dialog |
| Theme | Modern (Mica) | **Settings > Appearance** |
| Start in mini window | Off | **Settings > Start in mini window** |
| Voice commands | Off | **Settings > Voice commands**; fully offline when enabled |
| Recording audio | Microphone and system audio off | Recording options |
| AI assistants | Off | **Settings > AI assistants** |
