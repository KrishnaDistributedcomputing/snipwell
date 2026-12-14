# Changelog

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
