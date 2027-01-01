# Install the Snipwell VS Code extension: step-by-step picture guide

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

This guide shows, picture by picture, how to install **Snipwell: Snip & Share Screenshots with AI Agents**, the Snipwell extension for Visual Studio Code (ID `krishna-venkataraman.snipwell`, version 0.2.3, published by **Apps By Krishna**).

There are three ways to install it. Pick one:

- [Method A: search in the Extensions view](#method-a-search-in-the-extensions-view) (easiest)
- [Method B: the Quick Open command](#method-b-the-quick-open-command)
- [Method C: from a downloaded .vsix file](#method-c-from-a-downloaded-vsix-file) (works offline or when the Marketplace is blocked)

Red boxes in the pictures mark what to click or look at.

> **About the publisher name.** The extension is published by **Apps By Krishna**. For a while, VS Code and the Marketplace may still show the earlier publisher name, *Krishna Venkataraman*, in some places, such as the trust prompt or the details of an extension installed from a file. That is the same publisher: check that the extension ID is `krishna-venkataraman.snipwell`.

## Contents

- [1. Before you start](#1-before-you-start)
- [Method A: search in the Extensions view](#method-a-search-in-the-extensions-view)
- [Method B: the Quick Open command](#method-b-the-quick-open-command)
- [Method C: from a downloaded .vsix file](#method-c-from-a-downloaded-vsix-file)
- [2. After installing](#2-after-installing)
- [3. Troubleshooting](#3-troubleshooting)
- [4. Updating and uninstalling](#4-updating-and-uninstalling)

## 1. Before you start

1. **Install Visual Studio Code.** You need VS Code 1.101 or newer. Download it from [code.visualstudio.com](https://code.visualstudio.com/).
2. **Install the Snipwell app (Windows).** The spec image features of the extension work on any platform, but the Snipwell connection needs Windows 10 or 11 and [Snipwell 1.3.18, the current release](https://github.com/KrishnaDistributedcomputing/snipwell/releases/latest). On the release page, download **Snipwell-Setup-1.3.18.exe**, check its SHA-256 as described in the [README](../README.md#verify-the-download), and run it. If you also plan to install the extension from a file (Method C), download **snipwell-0.2.3.vsix** from the same page.

![An earlier Snipwell release page, with the Windows installer and the VS Code extension file marked. The current extension download is on the Snipwell 1.3.12 release](images/install-vscode/01-release-downloads.png)

*The release page. The red boxes mark the Windows installer and the .vsix file for the extension.*

3. **Know what the extension looks like.** On the [Marketplace page](https://marketplace.visualstudio.com/items?itemName=krishna-venkataraman.snipwell), the extension is listed under **Apps By Krishna**. The page also shows the Quick Open command used in Method B.

![The Snipwell extension on the Visual Studio Marketplace, published by Apps By Krishna](images/install-vscode/02-marketplace-page.png)

*The Marketplace page. The publisher **Apps By Krishna** and the install command are marked.*

## Method A: search in the Extensions view

1. **Open the Extensions view.** In VS Code, click the **Extensions** icon in the activity bar on the left, or press **Ctrl+Shift+X**.

![The Extensions view in VS Code with the empty search box](images/install-vscode/03-extensions-view.png)

*The Extensions icon and the search box are marked.*

2. **Search for Snipwell.** Type `snipwell` in the search box. In the results, pick **Snipwell: Snip & Share Screenshots with AI Agents** by **Apps By Krishna**.

![Search results for snipwell, showing the extension by Apps By Krishna with an Install button](images/install-vscode/04-search-result.png)

*The result by **Apps By Krishna**, with its **Install** button.*

3. **Click Install.** You can click **Install** right in the list, or click the extension first to open its page and check the name, publisher and description, then click **Install** there.

![The extension page showing the publisher Apps By Krishna and the Install button](images/install-vscode/05-details-install.png)

*The extension page shows the publisher **Apps By Krishna** and the **Install** button.*

4. **Trust the publisher if asked.** The first time you install an extension from a publisher, VS Code asks whether you trust the publisher. Check the name and the ID, then click **Trust Publisher & Install**.

![The prompt asking whether you trust the publisher, with the Trust Publisher and Install button](images/install-vscode/06-trust-publisher.png)

*Click **Trust Publisher & Install**. For now, this prompt may still show the earlier publisher name, *Krishna Venkataraman*; it is the same publisher.*

5. **Check that it is installed.** The page now shows **Disable** and **Uninstall** buttons instead of **Install**, and the Snipwell icon appears in the activity bar.

![The extension page after installing, with Disable and Uninstall buttons](images/install-vscode/07-installed.png)

*Installed: the **Disable** and **Uninstall** buttons are shown.*

## Method B: the Quick Open command

1. **Open Quick Open.** Press **Ctrl+P**.
2. **Type the install command.** Type `ext install krishna-venkataraman.snipwell` and press **Enter**. VS Code downloads and installs the extension from the Marketplace.

![Quick Open with the command ext install krishna-venkataraman.snipwell](images/install-vscode/08-quick-open-command.png)

*Quick Open with the install command, ready to run with Enter.*

3. **Check that it is installed.** Open the Extensions view (Ctrl+Shift+X) and type `snipwell`. The extension shows a gear icon instead of **Install**, and its page shows **Disable** and **Uninstall**, as in [step 5 of Method A](#method-a-search-in-the-extensions-view). If VS Code asks whether you trust the publisher, click **Trust Publisher & Install**.

![The extension page after installing, with Disable and Uninstall buttons](images/install-vscode/07-installed.png)

*After installing with the command, the extension page looks like this.*

## Method C: from a downloaded .vsix file

Use this if your PC cannot reach the Marketplace, or if your organisation installs extensions from files.

1. **Download the file.** Get [snipwell-0.2.3.vsix](https://github.com/KrishnaDistributedcomputing/snipwell/releases/download/v1.3.12/snipwell-0.2.3.vsix) from the [1.3.12 release](https://github.com/KrishnaDistributedcomputing/snipwell/releases/tag/v1.3.12) (see [Before you start](#1-before-you-start)).
2. **Check the download (recommended).** In PowerShell, in the folder where you saved the file:

   ```powershell
   Get-FileHash .\snipwell-0.2.3.vsix -Algorithm SHA256
   ```

   For 0.2.3 it should give `7e219d3b5baa3ce9ee0b38f360867e198f0610ac1922347a637e4d4109604305`. If it does not match, delete the file and download it again.
3. **Open the Extensions menu.** In VS Code, open the Extensions view (Ctrl+Shift+X) and click the **...** (Views and More Actions) button at the top of the view. Choose **Install from VSIX...**.

![The Extensions view menu with Install from VSIX marked](images/install-vscode/09-install-from-vsix-menu.png)

*The **...** menu, with **Install from VSIX...** marked.*

4. **Pick the file.** In the file window, go to the folder where you saved `snipwell-0.2.3.vsix`, select it, and click **Open** (or **Install**).

![The file window with snipwell-0.2.3.vsix selected](images/install-vscode/10-pick-vsix-file.png)

*Select `snipwell-0.2.3.vsix`, then click **Open**.*

5. **Check that it is installed.** VS Code shows "Completed installing extension." The extension appears under **Installed**. On its page, the **Installation** section shows **Source: VSIX**. Reload VS Code if it asks. When installed from a file, the extension may show the publisher ID `krishna-venkataraman` instead of **Apps By Krishna**; that is expected.

![The extension installed from a VSIX file, with Source VSIX in the Installation section](images/install-vscode/11-vsix-installed.png)

*Installed from a file: the list shows the extension, and its page shows **Source: VSIX**.*

**From a terminal instead.** You can also install the file with this command, run in the folder where you saved it:

```powershell
code --install-extension snipwell-0.2.3.vsix
```

## 2. After installing

1. **Find the Snipwell icon.** After installing, a new Snipwell icon (a bracket with a sparkle) appears in the activity bar on the left. Click it to open the **Snipwell: Spec Images** view, which lists the tagged screenshots in your workspace.

![The Snipwell Spec Images view opened from the Snipwell icon in the activity bar](images/install-vscode/12-snipwell-activity-bar.png)

*The Snipwell icon in the activity bar, marked, with the Spec Images view open.*

2. **Open the walkthrough.** Press **Ctrl+Shift+P**, type `Snipwell: Open getting started walkthrough` and press **Enter**. You can also open it from the **Walkthroughs** list on the VS Code Welcome page (**Get started with Snipwell specs**).

![The Command Palette with Snipwell: Open getting started walkthrough selected](images/install-vscode/13-walkthrough-command.png)

*The walkthrough command in the Command Palette.*

3. **Follow the steps.** The walkthrough takes you through opening your spec workspace, capturing with Snipwell, adding and tagging a capture, referencing it in your spec, and asking Copilot to find tagged screenshots.

![The Get started with Snipwell specs walkthrough](images/install-vscode/14-walkthrough.png)

*The **Get started with Snipwell specs** walkthrough.*

4. **Check the Snipwell connection (Windows).** Press **Ctrl+Shift+P**, type `Snipwell: Check status` and press **Enter**. The extension tells you whether it found the Snipwell app and whether assistant access is turned on in Snipwell. If Snipwell is not found, install [Snipwell 1.3.18, the current release](https://github.com/KrishnaDistributedcomputing/snipwell/releases/tag/v1.3.18) (the extension works with Snipwell 1.3 or newer).

![The Command Palette with Snipwell: Check status selected](images/install-vscode/15-check-status-command.png)

*Run **Snipwell: Check status** to confirm the extension can find Snipwell.*

5. **Connect Copilot.** To let Copilot ask Snipwell for captures, turn on **Let AI assistants use Snipwell** in Snipwell (**Settings > AI assistants**), then in Copilot Chat choose **Agent** mode and make sure the **Snipwell** tools are enabled. The [new developer guide](NEW-DEVELOPER-GUIDE.md) walks through this. Before you connect an assistant, read [Security best practices](SECURITY-BEST-PRACTICES.md).

## 3. Troubleshooting

**The extension does not show up in search.**
- Check your spelling: search for `snipwell`, or for the ID `@id:krishna-venkataraman.snipwell`.
- Make sure VS Code can reach the Marketplace. A company proxy or firewall can block it; ask IT, or use [Method C](#method-c-from-a-downloaded-vsix-file).
- Update VS Code to 1.101 or newer.
- Check that the result is by **Apps By Krishna** (or shows the ID `krishna-venkataraman.snipwell`).

**A warning badge appears on the Extensions icon.** A small badge with a number on the Extensions icon in the activity bar usually means an extension needs a reload or an update, for example after installing, updating or uninstalling. Click the icon: if a **Restart Extensions** or **Reload Required** button is shown, click it. Otherwise run **Developer: Reload Window** from the Command Palette (Ctrl+Shift+P). If an update is waiting, open the extension page and click **Update**.

**"The editor could not be opened because the file was not found."** This happens when you open a file from inside a zip file, for example a spec or README in a downloaded zip that you have not extracted. Windows and VS Code show files inside the zip, but they are not real files on disk, so they cannot be saved or used by the extension. Right-click the zip in File Explorer, choose **Extract All...**, then open the extracted folder in VS Code (**File > Open Folder...**).

![The message The editor could not be opened because the file was not found](images/install-vscode/17-file-not-found.png)

*A file opened from inside a zip. Extract the zip first, then open the folder.*

**A note says Snipwell features are not available on this computer.** The Snipwell app runs on Windows. On macOS or Linux, commands such as **Snipwell: Check status** show a note that the Snipwell connection and status commands are not available. The spec image commands still work with image files.

![The note saying Snipwell is a Windows app, so the connection and status commands are not available](images/install-vscode/16-windows-only-note.png)

*On macOS or Linux, this note is expected. Spec images still work.*

**The extension is installed but the Snipwell icon is missing.** Reload VS Code (**Developer: Reload Window**). If the icon is still missing, right-click the activity bar and make sure **Snipwell** is ticked.

## 4. Updating and uninstalling

**Update.** If **Auto Update** is ticked on the extension page, VS Code updates the extension by itself. Otherwise open the extension page and click **Update** when it appears. If you installed from a .vsix file, download the newer .vsix from the release and install it the same way.

**Uninstall.**
1. Open the Extensions view (Ctrl+Shift+X) and click **Snipwell: Snip & Share Screenshots with AI Agents**.
2. Click the small arrow next to **Uninstall**, then click **Uninstall**.

![The Uninstall dropdown on the extension page, with Uninstall marked](images/install-vscode/18-uninstall-menu.png)

*The **Uninstall** menu on the extension page.*

3. If VS Code shows **Restart Extensions** or asks for a reload, click it, or run **Developer: Reload Window**.

![The extension after uninstalling, showing Restart Extensions and Restart Required](images/install-vscode/19-restart-extensions.png)

*After uninstalling, click **Restart Extensions** to finish.*

Uninstalling the extension does not uninstall the Snipwell app, and it does not delete spec images in your workspace.

## Related documents

- [Extension README](../vscode/README.md)
- [Help guide for the VS Code extension](../vscode/media/help/help.md)
- [New developer guide](NEW-DEVELOPER-GUIDE.md)
- [Security best practices](SECURITY-BEST-PRACTICES.md)
- [Publishing the VS Code extension](PUBLISHING-VSCODE.md)

## Connect

Created by [Krishna Venkataraman](https://www.linkedin.com/in/krishnavenk/), connect on LinkedIn.

## Feedback

- [Report a bug or suggest a feature](https://github.com/KrishnaDistributedcomputing/snipwell/issues/new/choose) on GitHub. Please remove private details first and do not attach screenshots that contain personal information.
- Questions and reviews for the VS Code extension: the [Marketplace Q&A](https://marketplace.visualstudio.com/items?itemName=krishna-venkataraman.snipwell&ssr=false#qna) and [ratings and reviews](https://marketplace.visualstudio.com/items?itemName=krishna-venkataraman.snipwell&ssr=false#review-details) tabs.
