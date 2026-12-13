# Krishna Capture: User Guide

Krishna Capture is a screenshot and screen recorder for Windows 10/11. This guide walks through install, capturing, editing, recording, shortcuts, settings and uninstall.

Screenshots are real captures of Krishna Capture 1.0.0. Areas that are not pictured (the region overlay, the mini window, recording and the Library) are described in text only.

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

## 1. Install and verify

1. Download `KrishnaCapture-Setup-1.0.0.exe` from the [latest release](https://github.com/KrishnaDistributedcomputing/krishna-capture/releases/download/v1.0.0/KrishnaCapture-Setup-1.0.0.exe).
2. **Verify it (recommended).** In PowerShell, in the folder you saved it to, run:

   ```powershell
   Get-FileHash .\KrishnaCapture-Setup-1.0.0.exe -Algorithm SHA256
   ```

   The result must be `97d6b66c30b0d4ff3ca199ed03ab7181d473b4edd0b99201b8f9e7ee484e3bbe`. If it is different, do not run the file.
3. Double-click the installer. The installer is not code-signed yet, so Windows SmartScreen may show **Windows protected your PC**. If the checksum matched, click **More info**, then **Run anyway**.
4. Follow the installer. It does not need administrator rights and installs to `%LOCALAPPDATA%\Programs\KrishnaCapture`. It adds a Start menu shortcut, and offers an optional desktop shortcut.
5. Leave **Launch Krishna Capture** ticked on the last page, or start it from the Start menu.

If your computer is managed by an organisation, its security policy may block unsigned apps. In that case ask your IT team; do not turn security features off.

## 2. First launch

![Capture page](images/01-capture-page.png)

The main window has an icon bar on the left:

- **Capture**: the home page. It shows your live hotkey, the mode and the status, the capture options and the buttons.
- **Library**: every capture as a thumbnail.
- **Editor**: annotate the current capture.
- **Settings**: shortcuts, appearance, mini window and voice.
- **About & Help** (the ? at the bottom, or F1): help topics, your shortcuts and troubleshooting.

On first launch a short welcome tip appears. Closing the window keeps Krishna Capture running in the notification area so your hotkeys keep working.

The **HOTKEY** line shows the key that is really in use. The default Capture key is PrintScreen. If another app already owns a key, Krishna Capture picks a free one and tells you once. (In the screenshot above, another app held PrintScreen, so it shows Ctrl+Shift+PrintScreen.)

## 3. Take a screenshot

1. On the **Capture** page pick a mode:
   - **Quick Capture** (all-in-one): the overlay lets you drag a region, click a window, or drag across the whole screen.
   - **Image**: a still screenshot.
   - **Video**: records the region you select (see [Record the screen](#7-record-the-screen)).
2. Optional settings on the page:
   - **Include cursor**: puts the mouse pointer in the shot.
   - **Copy to clipboard**: copies every capture.
   - **Open in editor**: opens each finished capture in the Editor.
   - **Delay (seconds)**: a countdown before the overlay appears.
3. Click **Capture**, or press your Capture hotkey.
4. The overlay freezes the screen. Drag a region, or click a window.
   - **Space** switches between region and window.
   - **Arrow keys** nudge the selection by 1 px (add **Shift** to resize it by 1 px).
   - Hold **Shift** to lock a square, **Ctrl** for 16:9, **Ctrl+Shift** for 4:3 while you drag.
   - **M** shows a magnifier.
   - **Enter** (or releasing the mouse) captures. **Esc** cancels.
5. The capture is saved and, if **Open in editor** is on, opens in the Editor.

Other buttons on the Capture page:

- **Repeat last**: captures the same rectangle again.
- **Scrolling capture**: select a region; Krishna Capture scrolls it and stitches the pages into one tall image. You can also scroll by hand while it samples.
- **Copy Text**: see [Copy Text (OCR)](#8-copy-text-ocr-colour-picker-and-screen-draw).
- **Record**: starts a video recording.
- **Mini window**: opens the small always-on-top panel.

## 4. Edit and annotate

![Editor](images/02-editor.png)

The Editor opens your capture fitted to the window and centred. It refits when you resize the window until you zoom yourself.

**Toolbar.** One row of icon buttons. Hover over a button to see its name. Buttons that do not fit go into the **...** menu at the end of the row.

- File: **Markup** (opens the full markup editor window), **Save copy**, **Copy path**, **Open folder**, **Reload**.
- Tools: **Arrow**, **Line**, **Rectangle**, **Ellipse**, **Step** (numbered stamps), **Highlight**, **Pen**, and more in the **...** menu.
- The **...** menu also holds **Crop**, **Select**, **Text**, **Callout**, **Tag**, **Undo**, **Redo**, **Bring forward**, **Send backward**, **Group**, **Flatten**, **Gold arrow**, **Teal highlight**, **Rotate** and **Save project**.

![Editor more menu](images/04-editor-more-menu.png)

**Using the tools**

- **Arrow, Line, Rectangle, Ellipse, Pen, Highlight**: drag on the image.
- **Step**: click the image to place the next numbered stamp (1, 2, 3...).
- **Text and Tag**: click the image to place them, then type.
- **Callout**: a note box with a pointer.
- **Crop**: drag the area to keep.
- **Select**: click an item to move it, change it or delete it.

![Editor annotations](images/03-editor-annotations.png)

**Tool options.** The slim row under the toolbar shows only what the current tool needs: arrow style (straight or double), colour, stroke width, font, size, bold and italic. When an annotation is selected you can also edit its text or delete it.

**Zoom.** Use the zoom slider, the **Fit** button (Ctrl+0) or **100%** (Ctrl+1). Small images are never enlarged past 100% when fitting.

**Undo and redo.** Ctrl+Z and Ctrl+Y, or the buttons in the **...** menu. **Flatten** (Ctrl+Alt+F) merges the annotations into the image.

## 5. Copy, save and export

- Captures are saved automatically to `Pictures\Krishna Capture` when they are taken.
- **Copy to clipboard** on the Capture page copies each new capture.
- **Save copy** writes the annotated image as a new PNG next to the original, named like `Krishna Capture 13 Dec 2026 3.14 PM_annotated.png`. The original is not changed.
- **Copy path** copies the file's path. **Open folder** shows it in File Explorer.
- **Save project** (in the **...** menu) writes an editable `.kcap` file (the image plus the annotation list) so you can keep editing later.

## 6. The mini window

The mini window is a small always-on-top panel for capturing without the main window.

- Open it with the **Mini window** button on the Capture page. To start with it every time, turn on **Settings > Start in mini window**.
- **Image / Video** switches what the big round button does.
- **Region, Window, Fullscreen** choose what to capture. Video always records a region.
- **Delay** cycles between off, 3 seconds and 5 seconds.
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

The Library shows every capture, newest first. Search matches names, tags and folders, and you can group by folder or by month. Click a thumbnail to select it, double-click to open it in the Editor, and use **Rename** or **Delete** for the selected file.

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
| Editor: fit image / actual size | Ctrl+0 / Ctrl+1 |
| Editor: undo / redo | Ctrl+Z / Ctrl+Y |
| Editor: flatten annotations | Ctrl+Alt+F |
| Overlay: capture / cancel | Enter (or release the mouse) / Esc |
| Overlay: switch region and window | Space |
| Overlay: nudge / resize selection by 1 px | Arrow keys / Shift+Arrow keys |
| Overlay: lock square / 16:9 / 4:3 | Hold Shift / Ctrl / Ctrl+Shift while dragging |
| Overlay: magnifier | M |

If another app already owns a key, Krishna Capture picks a free one and tells you once. Your live keys always show on the Capture page, in the mini window and in Help.

## 11. Settings

![Settings](images/05-settings.png)

- **Appearance**: choose a **Skin** (Modern (Mica), Aurora, Retro, Neon, Paper, Wolf, Polar Bear, Canada or Studio), an **App font** and an **App text size** (Small, Default, Large, Extra large). Your choices are remembered.
- **Start in mini window**: open the mini window instead of the main window at launch.
- **Shortcuts**: see and change every hotkey. **Suggest free key** fixes one action, **Auto-fix all conflicts** fixes all of them, and **Reset to default shortcuts** restores the defaults.
- **Voice commands**: off by default. Turn them on to use the offline Windows speech recognizer with a fixed list of phrases. Choose a wake phrase ("Hey Krishna") or push-to-talk (hold Ctrl+Shift+Space). A red dot in the title bar shows while the microphone is listening. Audio is never stored or sent.

Help is in the app too: press **F1** or click the **?** at the bottom of the icon bar.

![About and Help](images/06-about-help.png)

## 12. Where your files are saved

- **Captures**: `Pictures\Krishna Capture`. Names are built from the source app, the window title and the date, for example `Notepad - 13 Dec 2026 8.28 AM.png`. When the app or title is unknown it is left out, for example `Krishna Capture 13 Dec 2026 8.28 AM.png`.
- **Tags**: each capture has a small `.kcap.json` file next to it that stores its tags.
- **Settings**: `%APPDATA%\Krishna Capture`.
- **Logs**: `%LOCALAPPDATA%\Krishna Capture\logs`. They hold technical messages only and are never sent anywhere.

## 13. Uninstall

Open **Settings > Apps > Installed apps**, find **Krishna Capture**, and choose **Uninstall**. Uninstalling removes the program files. Your captures stay in your Pictures folder until you delete them.

## 14. Privacy

Krishna Capture is offline. It has no telemetry, analytics, crash upload, account or advertising, and makes no network connections. The only link to the internet is the LinkedIn link on the About page, which opens in your browser only when you click it. See [PRIVACY.md](../PRIVACY.md).
