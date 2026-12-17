# Privacy Policy: Snipwell

_Last updated: 16 December 2026 (applies to Snipwell 1.3.12)_

Snipwell is an offline Windows app. **It collects no data.**

- **No telemetry, analytics, crash upload or advertising.** The app makes no network connections.
- **No account.** There is nothing to sign in to.
- **Your captures stay on your PC.** Screenshots, recordings, projects and tags are saved only to folders you control (by default `Pictures\Snipwell`).
- **Copy Text (OCR)** uses the Windows OCR engine on your device. The image and the text never leave the PC.
- **UI Spec Sheet** (new in 1.3.12) reads a capture on your PC to describe its colours, contrast, text sizes and layout. The capture and the spec files it saves stay on your PC.
- **Voice commands** are off by default. When you turn them on, the Windows speech recognizer runs on the device with a fixed list of phrases. Audio is not stored or sent anywhere.
- **Microphone and system audio** in recordings are off by default and are only used when you turn them on.
- **Settings and logs** are stored locally in `%APPDATA%\Snipwell` and `%LOCALAPPDATA%\Snipwell\logs`. Logs hold technical messages only. They are never sent anywhere; you can share them yourself if you report a problem.
- **The only link to the internet** is the LinkedIn link on the About page. It opens in your browser only when you click it.

Uninstalling the app removes its program files. Your captures stay in your Pictures folder until you delete them.

Questions: contact Krishna Venkataraman through the LinkedIn link on the About page.

## AI assistants (optional, off by default)

If you turn on **Settings > AI assistants**, AI assistants you set up yourself (such as Claude Desktop, Cursor, VS Code or Claude Code) can ask Snipwell for screenshots through a local connector, `snipwell-mcp.exe`, which the assistant starts on your PC. It uses no network connection of its own. Every capture asks your permission first, a Snipwell icon shows while an assistant is connected, and every request is recorded in a log on your PC (`%LOCALAPPDATA%\Snipwell\mcp-audit.log`) that contains no images or text. When you approve a capture, the image (and any text read from it) is given to that assistant, and from then on the assistant's own privacy terms apply. Assistants can only read images in your Snipwell captures folder.
