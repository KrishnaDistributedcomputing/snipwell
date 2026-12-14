# VS Code extension release assets

The extension package is attached to a GitHub release. It is not committed to the repository.

| Asset | Version | Size (bytes) | SHA-256 |
| --- | --- | --- | --- |
| `snipwell-0.2.2.vsix` | 0.2.2 | 1225462 | `54aaf5005fd1b6a3f5d91487865fc079f917288292d524e90da5e662f3c72d93` |

0.2.2 adds limited Workspace Trust support and supersedes 0.2.1.

**Install:** in VS Code, open the Command Palette (Ctrl+Shift+P), run **Extensions: Install from VSIX...** and choose the file. Check the download first:

```powershell
Get-FileHash .\snipwell-0.2.2.vsix -Algorithm SHA256
```

The `vscode/` folder holds the extension's README, changelog, licence, help page, walkthrough pages, icon and screenshots. The README screenshots load from `vscode/media/docs/` on the `main` branch.
