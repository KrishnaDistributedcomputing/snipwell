# Capture guide: take an image, and where it goes

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

A step-by-step guide to every way Snipwell captures an image, and then how captures are stored and organised on your PC. It describes Snipwell 1.3.18 and only features that are in it. For the full tour of the app, see the [User guide](GUIDE.md). For assistant tools, see the [Tools reference](TOOLS-REFERENCE.md).

- [1. Before you start](#1-before-you-start)
- [2. Pick a way to capture](#2-pick-a-way-to-capture)
- [3. Step by step](#3-step-by-step)
- [4. After the capture: edit, save and copy](#4-after-the-capture-edit-save-and-copy)
- [5. Where captures are stored](#5-where-captures-are-stored)
- [6. Library, search, export and delete](#6-library-search-export-and-delete)
- [7. Assistant captures and your own: who owns what](#7-assistant-captures-and-your-own-who-owns-what)
- [8. Known gaps](#8-known-gaps)

## 1. Before you start

- Open Snipwell once. The **Capture** page shows your live capture key in the **HOTKEY** line. The default is **PrintScreen**. If another app already owns that key, Snipwell picks a free one (for example Ctrl+Shift+PrintScreen) and tells you once. If PrintScreen opens Windows' own screen capture, turn that off in **Settings > Accessibility > Keyboard > Use the Print screen key to open screen capture**.
- Everything stays on your PC. Snipwell never uploads a capture.
- Captures are saved automatically the moment you take them. You do not have to press Save.

## 2. Pick a way to capture

| I want to capture... | Use | Key or button |
| --- | --- | --- |
| Any area or a window (my choice at the time) | **Image > Region**: the overlay | PrintScreen, or the **Capture region** button |
| One window | The **Window** tile, overlay in window mode, or the mini window's **Window** button | **Space** in the overlay; **Alt+PrintScreen** |
| Everything on all my screens | The **Full screen** tile or the mini window's **Full screen** button | **Ctrl+Alt+PrintScreen** |
| The same area again | **Repeat last** | **Ctrl+Shift+R** |
| A long page that scrolls | **Scrolling** tile | The scrolling capture button; **Ctrl+Alt+S** |
| Text from the screen, not an image | **Copy Text (OCR)** | **Ctrl+Shift+T** |
| A video | **Video** | **Shift+F9**; stop with **Shift+F10** |
| Something I want an assistant to look at | Ask your AI assistant | A Snipwell prompt asks you first |

The keys **Alt+PrintScreen**, **Ctrl+Alt+PrintScreen** and **Ctrl+Alt+S** are the default keys of the built-in Window, Full screen and Scrolling presets. Snipwell does not take a key that another program is using, so a key may differ on your PC. The buttons always work.

```mermaid
flowchart TD
    A["What do you want?"] --> B{"An image, text,<br/>or a video?"}
    B -->|"video"| V["Record: Shift+F9<br/>stop with Shift+F10"]
    B -->|"text"| T["Copy Text: Ctrl+Shift+T"]
    B -->|"image"| C{"Who takes it?"}
    C -->|"an AI assistant"| AI["Ask the assistant.<br/>Snipwell prompts you first"]
    C -->|"me"| D{"How much?"}
    D -->|"I will choose<br/>at the time"| Q["PrintScreen<br/>drag a region or click a window"]
    D -->|"the same as last time"| R["Repeat last<br/>Ctrl+Shift+R"]
    D -->|"the whole screen"| F["Full screen<br/>Ctrl+Alt+PrintScreen"]
    D -->|"a long scrolling page"| S["Scrolling capture<br/>Ctrl+Alt+S"]
    class A,B,C,D core
    class V,T,Q,R,F,S safe
    class AI warn
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

## 3. Step by step

### 3.1 Capture an area (Quick Capture)

1. Press **PrintScreen**. (Or open Snipwell, choose **Image** and the **Region** tile on the Capture page, and click **Capture region**.)
2. The screen freezes and the overlay appears. A marching border shows your selection.
3. **Drag** across the area you want. To capture a window instead, press **Space** and **click** the window. Press **Space** again to go back to dragging.
4. Fine-tune it if you like:
   - **Arrow keys** move the selection by 1 pixel. **Shift+Arrow** resizes it by 1 pixel.
   - Hold **Shift** while dragging for a square. Hold **Ctrl** for 16:9. Hold **Ctrl+Shift** for 4:3.
   - Press **M** to show or hide the magnifier.
5. Release the mouse button, or press **Enter**, to take the capture. Press **Esc** to cancel.
6. Snipwell saves the image to your captures folder ([section 5](#5-where-captures-are-stored)). **After capture** on the Capture page decides what happens next: **Open editor**, **Copy** or **Save to library**.

Tip: leave **Include cursor** off unless you need the mouse pointer in the picture.

### 3.2 Capture a window

1. Press **PrintScreen**, then **Space** to switch the overlay to window mode. Or press **Alt+PrintScreen** (the Window preset).
2. Move the mouse over the window you want. It is highlighted.
3. **Click** it, or press **Enter**.
4. The capture is saved as in 3.1.

In the mini window ([3.7](#37-the-mini-window)), choose **Window** instead of **Region**.

### 3.3 Capture the full screen

1. Open the mini window (the **Mini window** button on the Capture page).
2. Choose **Image**, then **Full screen**.
3. Click the big **Capture** button. The mini window hides itself first, so it is not in the picture.
4. Snipwell captures the whole screen area in one image. With several monitors, that is the combined area of all of them. The capture is saved as in 3.1.

Or press **Ctrl+Alt+PrintScreen** (the Full screen preset).

### 3.4 Use a delay (timer)

A delay lets you open a menu or hover tip before the capture is taken.

1. On the **Capture** page, set **Delay (seconds)**. It accepts 0 to 60.
2. Click the main button, for example **Capture region**.
3. A countdown window appears in the middle of the screen. It is closed before the screen is frozen, so it is not in the picture.
4. When the countdown ends, the overlay appears. Select your area as in 3.1.

In the mini window, the **Delay** button cycles through **off**, **3 s** and **5 s**.

### 3.5 Repeat the last capture

1. Take any area capture first.
2. Click **Repeat last**, or press **Ctrl+Shift+R**.
3. Snipwell captures exactly the same rectangle again and saves it as a new file. There has to be an earlier capture to repeat.

### 3.6 Scrolling capture

1. Scroll the page to the top, and keep the mouse pointer over the window you want to capture.
2. On the Capture page, select the **Scrolling** tile and click **Start scrolling capture** (or press **Ctrl+Alt+S**).
3. Drag the area to capture.
4. Snipwell scrolls the window under the pointer with the mouse wheel, takes strips, and stitches them into one tall image. It scrolls up to 12 times.
5. The result is saved as in 3.1.

Scrolling capture is something Snipwell does for you, in the app. AI assistants cannot scroll or send input. (Passive scroll capture for assistants is planned for 1.4.)

### 3.7 The mini window

The mini window is a small, light panel that stays on top, so you can capture without the main window.

1. Click **Mini window** on the Capture page. (To start with it every time, turn on **Settings > Start in mini window**.)
2. Choose **Image** or **Video**, then **Region**, **Window** or **Full screen**. (Video always records a region.)
3. Optional: click **Delay** to pick off, 3 s or 5 s.
4. Click the big button (**Capture**, or **Record** in video mode).
5. The mini window hides, you make your selection, and the capture is saved.

The mini window is never part of a capture or a recording.

![Mini window](images/snipwell-1.3.18-mini-window.png)

### 3.8 The notification area (tray)

The [User guide](GUIDE.md#2-what-happens-when-i-start-snipwell-for-the-first-time) says that closing the main window keeps Snipwell running in the notification area, so your capture keys keep working. Snipwell's engine defines a tray menu with **Capture**, **Open Capture Window**, **Library**, **Settings**, **Shortcuts (F1)** and **Quit Snipwell**. Use the capture keys or the Capture page if the menu is not offered on your PC.

When an AI assistant is connected, a separate Snipwell icon shows in the notification area. Its menu lets you revoke "allow for this session" permissions, open the activity log and disconnect the assistant.

### 3.9 Copy text from the screen (OCR)

1. Press **Ctrl+Shift+T**, or click **Copy Text** on the Capture page.
2. Drag across the words you want.
3. The text is recognised on your PC and copied to the clipboard. Paste it anywhere.

No image is saved by this. If nothing is found, check that a Windows OCR language is installed for that language.

### 3.10 Record the screen (short version)

1. On the Capture page choose **Video** and click **Record** (or press **Shift+F9**).
2. Drag the area to record.
3. Press **Shift+F9** to pause or resume, and **Shift+F10** to stop.

The recording is an MP4 saved in your captures folder, named like `Snipwell_record_<date and time>.mp4`. See the [User guide](GUIDE.md#7-how-do-i-record-the-screen) for details.

### 3.11 Ask an AI assistant to capture

You need an assistant connected and the switch turned on. If you have not done that yet, follow [GUIDE.md](GUIDE.md#17-how-do-i-connect-an-ai-assistant) first.

1. In **Settings > AI assistants**, check that **Let AI assistants use Snipwell** is on.
2. Ask your assistant in plain words, for example: "Capture my Chrome window and tell me why this page looks broken".
3. A **Snipwell** prompt appears on your screen. It says which assistant is asking and what it wants to capture (a screen, a window or an area). Click **Allow once**, **Allow for this session**, or **Deny**. If you do nothing for 60 seconds, it is denied.
4. After you allow it, the assistant gets the image (and the text on it, if it asked).
5. By default the full-size picture is also saved in your captures folder, in a month subfolder ([section 5](#5-where-captures-are-stored)), and marked as made by an assistant. You can turn that off with **Save assistant captures to the Library**.

Useful follow-ups: "Box the error and blur the customer names", "Save that as a PNG in the folder called Bug 142", "Open it in Snipwell". See [EXAMPLES.md](EXAMPLES.md) and the [Tools reference](TOOLS-REFERENCE.md).

## 4. After the capture: edit, save and copy

```mermaid
flowchart TD
    A["You take a capture"] --> B["Image saved straight away<br/>to the captures folder"]
    B --> C["Added to the Library list<br/>and a small sidecar file is written"]
    B --> D{"Copy to clipboard on?"}
    D -->|"yes"| E["Image copied to the clipboard"]
    D -->|"no"| F["Nothing copied"]
    B --> G{"Open in editor on?"}
    G -->|"yes"| H["Editor opens the capture"]
    G -->|"no"| I["Stays in the Library"]
    H --> J["Mark it up: arrows, boxes,<br/>text, blur and more"]
    J --> K["Save copy: new file<br/>name_annotated.png"]
    J --> L["Save project: .kcap file<br/>keep editing later"]
    class A,B,C core
    class D,G warn
    class E,F,I,H,J ext
    class K,L safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

1. **The capture is already saved.** The original file is never changed by markup.
2. In the **Editor**, mark it up with the colour-grouped toolbar: **Edit** (teal), **Annotate** (violet), **View** (amber) and **File** (slate-blue). Tools that do not fit go into the **...** menu. See [GUIDE.md](GUIDE.md#4-how-do-i-edit-and-annotate-a-capture). Press **B** to choose **Blur**, drag over private details, and set the strength (0% to 100%) and style: Smooth blur, Pixelate (mosaic) or Frosted. Blur below 100% can leave text readable; for private details click **Use solid fill** (100%, solid fill with square corners). Select a region and click **Delete region** on the right to remove it. See [Hide private details](GUIDE.md#how-do-i-hide-private-details-with-blur-or-pixelate).
3. Click **Save copy** to write the marked-up image as a **new PNG next to the original**, named like `Snipwell 13 Dec 2026 3.14 PM_annotated.png`. If that name exists, Windows adds a number.
4. **Save project** (in the File group, or the **...** menu when the window is narrow) never overwrites the original capture. It writes a separate editable `.kcap` file beside it, holding the original image and the annotations. The `.kcap` file is Snipwell's editable project format and is different from the `.kcap.json` tag file. If the project contains a blurred area, Snipwell warns **This project still holds the original image**: choose **Export image** (the default) for a flattened image to share, **Save project** to keep the editable project, or **Cancel** to write nothing. The question is asked once per session for each project.
5. **Copy path** copies the file's path as text. **Open folder** shows the file in File Explorer.
6. **Copy** in the Editor toolbar (or **Ctrl+C**) copies the picture as you see it, with your marks, so you can paste it into other apps. **Ctrl+Z** undoes the last mark and **Ctrl+Y** redoes it.
7. **UI spec sheet** in the File group (or the **...** menu) opens the **UI spec sheet** for the capture: colours, contrast, text sizes and layout, which you can save as Markdown, design tokens (JSON), Figma tokens or an AI handoff prompt.
8. Press **Ctrl+P** or click **Print** in the File group to print the capture with its annotations.

**Clipboard.** Every image, text and colour copy from Snipwell is marked with Windows clipboard flags (`CanUploadToCloudClipboard` = 0) so Windows won't sync it to your other devices. **Settings > Keep captures in clipboard history** is on by default, so you can paste earlier copies with **Win+V** on this PC. Turn it off to exclude new copies from clipboard history as well, using `CanIncludeInClipboardHistory` = 0 and `ExcludeClipboardContentFromMonitorProcessing`.

## 5. Where captures are stored

### The default folder

Your captures go to your **Pictures** folder, in a folder called **Snipwell**:

```text
C:\Users\<you>\Pictures\Snipwell
```

Snipwell creates it the first time you capture. (With the Studio theme, the status bar at the bottom of the window shows the folder in use.) Snipwell keeps its other files elsewhere ([below](#other-files-snipwell-keeps)).

Files you capture yourself are saved **directly in this folder**. Files that an AI assistant makes go into subfolders, so they are easy to tell apart ([section 7](#7-assistant-captures-and-your-own-who-owns-what)).

### File names

| What | Pattern | Example |
| --- | --- | --- |
| Your capture | The app, the window title, then the date and time, with any empty part left out | `Snipwell 13 Dec 2026 8.28 AM.png` |
| Same name already used | A number in brackets is added | `Snipwell 13 Dec 2026 8.28 AM (1).png` |
| A marked-up copy | The original name plus `_annotated` | `Snipwell 13 Dec 2026 8.28 AM_annotated.png` |
| A recording | `Snipwell_record_<date and time>.mp4` | |
| An assistant's capture | `Snipwell AI <date> <time> <kind>.png` | `Snipwell AI 2026-12-14 09-15-42 window.png` |
| An assistant's file with a name you asked for | Your name, cleaned up | `Bug 142 before.png` |

Rules that Snipwell applies to every name:

- Characters Windows does not allow (`< > : " / \ | ? *`) and control characters are removed.
- Trailing dots and spaces are removed, and names are cut at about 120 characters.
- An empty name becomes `Capture`.
- Snipwell never overwrites an existing file. It adds a number instead. (An assistant's files use " (2)", " (3)" and so on.)
- When an assistant asks for a name, reserved Windows names (such as CON, NUL or COM1) are refused, and it cannot put the file in another folder by typing a path.
- Library rename refuses reserved Windows names: CON, PRN, AUX, NUL, COM1–COM9 and LPT1–LPT9. Choose another name.

### File formats

| What | Format |
| --- | --- |
| Your captures | **PNG** by default. JPEG is available (see below) |
| Marked-up copies from **Save copy** | PNG |
| Editable projects | `.kcap` (a small archive beside the original capture that holds the original image and the list of markup; saving it never overwrites the original) |
| Recordings | MP4 (H.264) |
| Assistant captures and edits | PNG, or JPEG when the assistant asks for it (JPEG has no transparency) |
| Images an assistant can read | PNG, JPEG, GIF and BMP files up to 64 MB, inside the captures folder |

### Sidecar files and tags

Next to each saved image, Snipwell keeps a small text file, called a **sidecar**, named after the image with `.kcap.json` added:

```text
Snipwell 13 Dec 2026 8.28 AM.png
Snipwell 13 Dec 2026 8.28 AM.png.kcap.json
```

The sidecar holds the file's **tags** (words you or the Library add), its **automatic tags** (such as the source app, the date, or `ai-assistant`), whether it is pinned, and when it was created. It is plain JSON on your PC. It holds no image data. Older versions used `.flick.json`, which Snipwell can still read.

When history is on (the default), Snipwell also keeps an index of your recent captures, `history.json`, in its own data folder. The Library lists captures from that index. By default the index forgets captures older than 30 days (the image files are not deleted), unless they are pinned.

### Projects

A "project" is just a folder inside the captures folder. Snipwell does not create them for your own captures. An assistant can save a file into a project folder if you ask it to (for example "put it in a project called Bug 142"). The folder is created one level under the captures folder, with a cleaned-up name. Assistant exports go into a folder called **Exports** unless you name a project.

### Example folder tree

```text
C:\Users\<you>\Pictures\Snipwell\
├── Snipwell 13 Dec 2026 8.28 AM.png                      you captured this
├── Snipwell 13 Dec 2026 8.28 AM.png.kcap.json            its tags and details
├── Notepad - 13 Dec 2026 8.31 AM.png
├── Notepad - 13 Dec 2026 8.31 AM.png.kcap.json
├── Notepad - 13 Dec 2026 8.31 AM_annotated.png           Save copy
├── Snipwell_record_<date and time>.mp4                    a recording
├── 2026-12\                                               assistant files, by month
│   ├── Snipwell AI 2026-12-14 09-15-42 window.png
│   ├── Snipwell AI 2026-12-14 09-15-42 window.png.kcap.json
│   └── Snipwell AI 2026-12-14 09-17-10 edit.png
├── Exports\                                               assistant exports
│   └── Snipwell AI 2026-12-14 09-20-03 export.jpg
└── Bug 142\                                               an assistant project folder
    └── Bug 142 before.png
```

```mermaid
flowchart TD
    P["Pictures"] --> R["Snipwell<br/>default captures folder"]
    R --> Y["Your captures<br/>name.png and name.png.kcap.json<br/>annotated copies, recordings"]
    R --> M["YYYY-MM folder<br/>assistant captures and edits"]
    R --> X["Exports folder<br/>assistant exports"]
    R --> J["Project folder<br/>one level, named by the assistant request"]
    class P ext
    class R core
    class Y safe
    class M,X,J warn
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

### How a capture travels from the screen to the disk

```mermaid
flowchart LR
    A["Screen"] --> B["Freeze or grab<br/>the pixels"]
    B --> C["Cursor added<br/>if Include cursor is on"]
    C --> D["Crop to your<br/>selection"]
    D --> E["Build the file name<br/>and clean it"]
    E --> F["Pick a free name<br/>add (1) if needed"]
    F --> G["Write PNG or JPEG<br/>to the captures folder"]
    G --> H["Restrict the file<br/>to your Windows account"]
    G --> I["Write the sidecar<br/>and Library entry"]
    G --> J["Copy to clipboard<br/>if on"]
    class A,B,C,D core
    class E,F,G warn
    class H,I,J safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

By default, Snipwell sets each saved file so that only your Windows account has access to it.

### Change the folder or the format

The 1.3 app window has no control for the captures folder or the image format. They are options in Snipwell's settings file:

1. Close Snipwell completely.
2. Open `%APPDATA%\Snipwell\settings.toml` in Notepad.
3. Add or change a line, using single quotes so that backslashes are kept:

   ```toml
   save_folder = 'D:\Screenshots'
   image_format = "jpg"
   jpeg_quality = 90
   ```

   `save_folder` is the new folder. `image_format` is `"png"` (default) or `"jpg"`. `jpeg_quality` is 1 to 100 (default 92).
4. Save the file and start Snipwell. Your next capture goes to the new folder.

Also:

- An assistant's files follow the same folder (month, Exports and project folders are created inside it).
- Changing the folder does not move files you already have. Move them yourself, together with their `.kcap.json` files.
- An administrator can force the folder with the `ForceSaveFolder` policy. Then your setting is ignored. See the [Administrator guide](ADMIN-GUIDE.md).
- The filename pattern is `filename_template` in the same file. Its default is `{app} - {title} - {date_long} {time_12h}`.

### Other files Snipwell keeps

| What | Where |
| --- | --- |
| Settings (`settings.toml`) | `%APPDATA%\Snipwell` |
| Library index (`history.json`), logs, the assistant activity log and other data | `%LOCALAPPDATA%\Snipwell` |
| Assistant connector settings (`mcp.json`) | `%APPDATA%\Snipwell` |

See [SECURITY.md](SECURITY.md#12-data-snipwell-stores) for the full list. Nothing here is uploaded.

## 6. Library, search, export and delete

### The Library

Open the **Library** page (or press **Ctrl+Shift+L**). It shows your recent captures as thumbnails, newest first (up to 200 at a time).

- **Search** matches the file name, the tags and the folder name.
- **Group** by folder or by month.
- **Double-click** a thumbnail to open it in the Editor.
- **Rename** changes the file name of the selected image. Library rename refuses reserved Windows names: CON, PRN, AUX, NUL, COM1–COM9 and LPT1–LPT9. Choose another name.
- **Delete** removes it (see below).
- **Right-click** a thumbnail in the Library or in Recent captures to choose **Copy image**, **Print…**, **Edit metadata...** (edit its tags), **UI spec sheet...** or **Move to Recycle Bin**.
- **Find where a file is stored.** Right-click an image or a recording in the Library. The top of the menu shows the folder, for example `C:\Users\<you>\Pictures\Snipwell`; long paths are shortened in the middle, and hovering shows the full path. **Open file location** opens File Explorer with the file selected, and **Copy file path** copies the full path to the clipboard. Both actions are also in the Recent captures right-click menu, for images and recordings. If the file was moved or deleted, the menu shows **File not found** and **Open file location** is disabled.

### Search by an assistant

An assistant can use `list_recent_captures` and `search_captures`. Search matches file names, tags, kind, app, date and who made the file. It does not search the text inside pictures. To find text in one image, the assistant uses `read_text` with `find`.

### Export

- **By you:** use **Save copy** in the Editor for a marked-up PNG, or copy the file from File Explorer like any other file.
- **By an assistant:** the `export` tool writes a PNG or JPEG copy, optionally resized, into the **Exports** folder or a project folder. It makes a new file and asks no extra question when "Make new files from captures" is on (the default).

### Delete

- **In the Library**, **Delete** moves the selected image and its `.kcap.json` sidecar to the **Recycle Bin**, so you can restore them. **Rename** renames the image and its sidecar together.
- **In File Explorer**, delete the image and its `.kcap.json` file together. They go to the Recycle Bin as usual.
- **By an assistant:** the `delete_capture` tool is off by default. When you turn it on, it moves one file at a time to the **Recycle Bin**, never permanently, and never a file outside the captures folder. It can recycle files that assistants made after a prompt. Recycling one of your own files needs the separate switch and asks you **every time**.

```mermaid
flowchart TD
    A["Delete requested"] --> W{"Who is asking?"}
    W -->|"you, in the Library"| L["Image file deleted<br/>by Snipwell"]
    W -->|"you, in File Explorer"| E["Recycle Bin<br/>restore from there"]
    W -->|"an assistant"| S{"Switch on?<br/>(off by default)"}
    S -->|"no"| X["Tool not available"]
    S -->|"yes"| O{"Whose file?"}
    O -->|"made by an assistant"| P["Prompt, then Recycle Bin"]
    O -->|"yours"| Q["Extra switch needed,<br/>prompt every time, then Recycle Bin"]
    class A,W,S,O core
    class L,X bad
    class E,P,Q safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

## 7. Assistant captures and your own: who owns what

Snipwell tells apart files **you** made from files an **assistant** made.

| | Your captures | Assistant captures |
| --- | --- | --- |
| Made by | The overlay, hotkeys, mini window, Repeat last, Scrolling capture, **Save copy** | A capture or edit tool called by an AI assistant |
| Location | Directly in the captures folder | A `YYYY-MM` month folder, an `Exports` folder, or a project folder |
| Name | `Snipwell 13 Dec 2026 8.28 AM.png` | `Snipwell AI <date> <time> <kind>.png`, or a name you asked for |
| Marked in the sidecar | No assistant tag | Automatic tags: `ai-assistant`, `kind:<kind>` and the date |
| Assistant can read it | Yes, if it is in the captures folder and library prompts allow | Yes |
| Assistant can change tags or rename | Only after a prompt **every time**, and only if the switch is on | Yes, without asking (these are the assistant's own files) |
| Assistant can delete it | Only with its own switch, a prompt every time, and only to the Recycle Bin | Only with the switch on and a prompt, only to the Recycle Bin |

The ownership mark is the `ai-assistant` automatic tag that Snipwell adds itself to files an assistant makes. A tag that you or an assistant types does not count, so an assistant cannot make your file its own by tagging it.

To keep assistant files out of your Library, turn off **Save assistant captures to the Library** in **Settings > AI assistants**. The assistant still gets the image, but nothing is saved.

```mermaid
flowchart LR
    subgraph Mine["Your captures"]
        A1["Overlay, hotkey, mini window"] --> A2["Captures folder<br/>name.png"]
        A2 --> A3["Sidecar: no assistant tag"]
    end
    subgraph Theirs["Assistant captures"]
        B1["Assistant tool<br/>after you click Allow"] --> B2["Month, Exports<br/>or project folder"]
        B2 --> B3["Sidecar: ai-assistant tag"]
    end
    A3 --> Z["Library<br/>shows both"]
    B3 --> Z
    class A1,A2,A3 safe
    class B1,B2,B3 warn
    class Z core
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

## 8. Known gaps

- The app window has no setting for the captures folder or the image format yet. Use the settings file ([section 5](#change-the-folder-or-the-format)).
- The Library list comes from Snipwell's history index. By default, captures older than 30 days drop off the list, although the files stay on disk.
- Assistant capture tools take no file name, project or delay. Only the edit and export tools take a name and a project.
- Recording and passive scroll capture for assistants are planned for 1.4.
- Text added by an assistant's edit uses a basic pixel font.
