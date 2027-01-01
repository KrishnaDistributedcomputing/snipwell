# Ask Copilot to find tagged screenshots

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

Part of Snipwell for VS Code 0.2.3, which works with the Snipwell Windows app 1.3 or newer (current release 1.3.19).

1. Open Copilot Chat in **Agent** mode.
2. Make sure the **Find Snipwell spec images** tool (`#specImages`) is enabled in the tools list.
3. Ask, for example: **"Find the screenshots tagged login"** or **"Which spec images cover REQ-12? Cite them in the spec."**

Copilot gets each match's id, title, tags, requirement, path and a ready-to-paste markdown reference. The tool only reads files in your workspace.

Optionally, connect Snipwell's own capture tools too: turn on AI assistant access in Snipwell > Settings > AI assistants, then enable the **Snipwell** tools in Copilot.

[Open help](command:snipwell.openHelp)

![The help page](../docs/10-help.png)

*The help page, opened with Snipwell: Open help.*
