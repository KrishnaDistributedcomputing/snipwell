# Krishna Capture: Screenshot & Screen Recorder

A fast, secure, offline screen capture and screen recording app for Windows 10/11, by Krishna Venkataraman.

Krishna Capture captures regions, windows and the full screen, edits captures with annotations, and records the screen to MP4. It works fully offline, has no telemetry, and keeps your captures on your PC. See [PRIVACY.md](PRIVACY.md).

## Download

**[Download KrishnaCapture-Setup-1.0.0.exe](https://github.com/KrishnaDistributedcomputing/krishna-capture/releases/download/v1.0.0/KrishnaCapture-Setup-1.0.0.exe)** (Windows x64, 80.5 MB)

All releases: https://github.com/KrishnaDistributedcomputing/krishna-capture/releases

The installer needs no administrator rights. It installs per user to `%LOCALAPPDATA%\Programs\KrishnaCapture`, adds a Start menu shortcut and an uninstaller, and includes the .NET runtime, so nothing else needs to be installed.

## Verify the download

Check that the file you downloaded is the original, unmodified file by comparing its SHA-256 checksum.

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

See [PRIVACY.md](PRIVACY.md).
