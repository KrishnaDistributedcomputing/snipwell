# Changelog

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

## 0.2.3

Works with the Snipwell Windows app 1.3 or newer. The current app release is Snipwell 1.3.18.

- New icon: the Snipwell capture frame with a sparkle, four small assistant heads, scissors and a dashed cut line. The icon is now 256 x 256 with transparent corners and stays readable at small sizes.
- New title: "Snipwell: Snip & Share Screenshots with AI Agents". The extension ID is unchanged.
- The Snipwell activity bar icon is now a simple outline icon, so it no longer shows as a grey square.
- Updated all README and help screenshots to show the new icon and title.
- Fixed the help page: its screenshots showed as plain text in the Markdown preview. They are now embedded and display normally.
- Added links to the new [Security best practices](https://github.com/KrishnaDistributedcomputing/snipwell/blob/main/docs/SECURITY-BEST-PRACTICES.md) guide in the README and the help page.
- Added Feedback and Connect sections to the README and the help page. The package now lists the public docs repository as its home page and GitHub Issues as its bug tracker.

## 0.2.2

- Workspace Trust: the extension now declares limited support for untrusted workspaces. In Restricted Mode it does not offer Snipwell as an MCP server, and the spec commands that add, edit, rename, delete, insert or generate files are turned off until the workspace is trusted. Browsing, preview, hover and diagnostics keep working.

## 0.2.1

- Added real VS Code screenshots to the README, the help page and the getting started walkthrough.
- Fixed "Snipwell: Open getting started walkthrough", which did nothing on macOS and Linux because those systems used the Windows-only message instead.

## 0.2.0

- Spec authoring: **Add capture to spec** (recent Snipwell capture, image file or clipboard image) with id, title, tags, requirement and notes, stored in `<image>.snip.json`.
- Edit metadata, rename an id with reference updates after confirmation, and delete to the Recycle Bin after confirmation.
- **Spec images** panel grouped by tag or by requirement, with filter.
- Markdown references <code>!&#91;title](path "snip:id")</code>: `snip:` completion, hover with thumbnail and metadata, Go to Definition, diagnostics for broken or unknown ids.
- **Generate figure index**.
- Copilot tool `snipwell_findSpecImages`.
- Help page and getting-started walkthrough centred on the spec workflow.

## 0.1.0

First release.

- Registers Snipwell's local connector as an MCP server with VS Code's MCP server definition provider API (VS Code 1.101 or newer).
- Detects Snipwell (per-user installer or Microsoft Store install) and offers the download page when it is missing.
- Status bar item showing whether Snipwell AI access is on, off or blocked by IT policy.
- Commands: Check status, Open captures folder, Show assistant activity log, Open Snipwell settings, Open documentation.
- Windows only for the Snipwell connection features.
