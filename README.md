# Krishna Capture: Screenshot & Screen Recorder

A fast, secure, offline screen capture and screen recording app for Windows 10/11, by Krishna Venkataraman.

Capture a region, a window or the full screen, mark it up in the built-in editor, and record the screen to MP4. It works fully offline, has no telemetry, and keeps your captures on your PC. See [PRIVACY.md](PRIVACY.md).

## Download

**[Download KrishnaCapture-Setup-1.0.0.exe](https://github.com/KrishnaDistributedcomputing/krishna-capture/releases/download/v1.0.0/KrishnaCapture-Setup-1.0.0.exe)** (Windows x64, 80.5 MB)

All releases: https://github.com/KrishnaDistributedcomputing/krishna-capture/releases

The installer needs no administrator rights. It installs per user to `%LOCALAPPDATA%\Programs\KrishnaCapture`, adds a Start menu shortcut and an uninstaller, and includes the .NET and Windows App SDK runtimes, so nothing else needs to be installed.

## What it looks like

| | |
|---|---|
| ![Capture page](docs/images/01-capture-page.png) | ![Editor](docs/images/02-editor.png) |
| **Capture page**: your live hotkey, capture mode, options and the Capture button. | **Editor**: a capture opens here, with the toolbar and tool options. |
| ![Editor annotations](docs/images/03-editor-annotations.png) | ![Editor more menu](docs/images/04-editor-more-menu.png) |
| **Annotations**: arrow, rectangle and highlight on a capture. | **More menu**: Crop, Select, Text, Callout, Tag, Undo and more. |
| ![Settings](docs/images/05-settings.png) | ![About and Help](docs/images/06-about-help.png) |
| **Settings**: skin, font, text size, shortcuts. | **About & Help**: searchable help and the privacy summary. |

All screenshots are real captures of Krishna Capture 1.0.0. The sample "Quarterly Overview" window in the editor shots is a made-up demo window, not real data.

## What it does

- **Capture** a region, a window or the full screen. Optional delay, cursor, scrolling capture and "repeat last".
- **Edit** with arrows, lines, shapes, numbered steps, highlighter, pen, text, callouts, tags and crop.
- **Record** the screen as an H.264 MP4.
- **Copy Text (OCR)** from anywhere on screen, using Windows OCR on your PC.
- **Mini window**: a small always-on-top panel for capturing without the main window.
- **Library** of all your captures with search and tags.
- Optional offline **voice commands**, nine skins, and adjustable text size.

## Quick start

1. Download and run the installer (see [the guide](docs/GUIDE.md#1-install-and-verify)).
2. Press your Capture hotkey (shown on the Capture page, PrintScreen by default) and drag over the area you want.
3. The capture opens in the Editor. Annotate, then save a copy, copy it, or open its folder.

**Full step-by-step guide: [docs/GUIDE.md](docs/GUIDE.md)**

## Verify the download

In PowerShell, in the folder where you saved the file:

```powershell
Get-FileHash .\KrishnaCapture-Setup-1.0.0.exe -Algorithm SHA256
```

The hash should be:

```
97d6b66c30b0d4ff3ca199ed03ab7181d473b4edd0b99201b8f9e7ee484e3bbe
```

The same checksum is published as `KrishnaCapture-Setup-1.0.0.exe.sha256` on the release page.

## A note about SmartScreen

This installer is not yet code-signed. Windows SmartScreen may show "Windows protected your PC". If you downloaded it from this page and the checksum matches, click **More info**, then **Run anyway**.

## Privacy

Krishna Capture is offline. It has no telemetry, no account and no network connections. The only link to the internet is the LinkedIn link on the About page, which opens in your browser only when you click it. See [PRIVACY.md](PRIVACY.md).
