# Privacy Policy: Snipwell

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

_Last updated: 31 December 2026 (applies to Snipwell 1.3.19)_

**Private by design.** Snipwell captures, edits, records and reads text on this PC. No account and no telemetry. Links open in your browser. If you turn on a local integration, the connected app has its own privacy settings.

Snipwell is an offline Windows app. **It collects no data.**

- **No telemetry, analytics, crash upload or advertising.** The app makes no network connections.
- **No account.** There is nothing to sign in to.
- **Your captures stay on your PC.** Screenshots, recordings, projects and tags are saved only to folders you control (by default `Pictures\Snipwell`).
- **Copy Text (OCR)** uses the Windows OCR engine on your device. The image and the text never leave the PC.
- **UI spec sheet** (new in 1.3.12) reads a capture on your PC to describe its colours, contrast, text sizes and layout. The capture and the spec files it saves stay on your PC.
- **Voice commands** are off by default. When you turn them on, the Windows speech recognizer runs on the device with a fixed list of phrases. Audio is not stored or sent anywhere.
- **Microphone and system audio** in recordings are off by default and are only used when you turn them on.
- **Settings and logs** are stored locally in `%APPDATA%\Snipwell` and `%LOCALAPPDATA%\Snipwell\logs`. Logs hold technical messages only. They are never sent anywhere; you can share them yourself if you report a problem.
- **The only link to the internet** is the LinkedIn link on the About page. It opens in your browser only when you click it.
- **Clipboard** (since 1.3.17). Every image, text and colour copy from Snipwell is marked with Windows clipboard flags so Windows won't sync it to your other devices (`CanUploadToCloudClipboard` = 0). **Settings > Keep captures in clipboard history** is on by default and lets you paste earlier copies with Win+V on this PC. Turn it off to also keep new copies out of clipboard history (`CanIncludeInClipboardHistory` = 0 and `ExcludeClipboardContentFromMonitorProcessing`). Since 1.3.18, clipboard memory is freed if a copy fails.
- **Blur and projects.** Blur is flattened into Copy, Save copy and Print. Blur below 100% can leave text readable, so Snipwell shows a caution; at 100% the region is a solid fill with square corners. Since 1.3.18, **Save project** never overwrites the original capture and writes a separate editable `.kcap` project beside it. A project keeps the original image, so Snipwell warns before saving a project that contains blurred areas. Share an exported image instead. These files all stay on your PC.
- **Settings for editing** stay on your PC: your last blur settings and your clipboard history choice.
- **Local file handling** (since 1.3.18). Helper programs start by their full paths, images are decoded only up to 64 megapixels, Library saves stay inside the Library folder even through links, and Library rename refuses reserved Windows names. None of this sends data anywhere.

Uninstalling the app removes its program files. Your captures stay in your Pictures folder until you delete them.

Questions: contact Krishna Venkataraman through the LinkedIn link on the About page.

## AI assistants (optional, off by default)

If you turn on **Settings > AI assistants**, AI assistants you set up yourself (such as Claude Desktop, Cursor, VS Code or Claude Code) can ask Snipwell for screenshots through a local connector, `snipwell-mcp.exe`, which the assistant starts on your PC. It uses no network connection of its own. Every capture asks your permission first, a Snipwell icon shows while an assistant is connected, and every request is recorded in a log on your PC (`%LOCALAPPDATA%\Snipwell\mcp-audit.log`) that contains no images or text. When you approve a capture, the image (and any text read from it) is given to that assistant, and from then on the assistant's own privacy terms apply. Assistants can only read images in your Snipwell captures folder. Since 1.3.18, an "open in Snipwell" request from an assistant opens only an image inside the captures folder, and requests older than 60 seconds are ignored. Assistants can read and open saved Library captures without asking first unless you turn on the setting that asks first; that setting is off by default.
