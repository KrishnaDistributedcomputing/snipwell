# VS Code extension release assets

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

The extension package is attached to a GitHub release ([Snipwell 1.3.12](https://github.com/KrishnaDistributedcomputing/snipwell/releases/tag/v1.3.12), next to that release's Windows installer; direct download: [snipwell-0.2.3.vsix](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.12/snipwell-0.2.3.vsix)). It is not committed to the repository.

| Asset | Version | Size (bytes) | SHA-256 |
| --- | --- | --- | --- |
| `snipwell-0.2.3.vsix` | 0.2.3 | 2302217 | `7e219d3b5baa3ce9ee0b38f360867e198f0610ac1922347a637e4d4109604305` |

0.2.3 adds a new icon and title (Snipwell: Snip & Share Screenshots with AI Agents), new screenshots, the security best practices guide, and a fix for the help page images. It supersedes 0.2.2.

**Install:** in VS Code, open the Command Palette (Ctrl+Shift+P), run **Extensions: Install from VSIX...** and choose the file. Check the download first:

```powershell
Get-FileHash .\snipwell-0.2.3.vsix -Algorithm SHA256
```

The `vscode/` folder holds the extension's README, changelog, licence, help page, walkthrough pages, icon and screenshots. The README screenshots load from `vscode/media/docs/` on the `main` branch.
