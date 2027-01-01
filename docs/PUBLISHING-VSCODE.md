# Publishing Snipwell for VS Code

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

This guide explains, step by step, how the **Snipwell** extension for VS Code is packaged and published to the Visual Studio Marketplace, how to update it later, and what to do when something goes wrong. It also covers the optional command-line and Open VSX routes, and how to unpublish or remove the extension.

**Current state (14 December 2026):**

- The Marketplace publisher **Krishna Venkataraman** (ID `krishna-venkataraman`) exists: [publisher page](https://marketplace.visualstudio.com/manage/publishers/krishna-venkataraman). It was created through the web page with Krishna's Microsoft account, without a personal access token.
- Nothing has been uploaded yet. The upload waits until the GitHub docs are pushed, because the extension README shows its screenshots from `https://raw.githubusercontent.com/KrishnaDistributedcomputing/snipwell/main/vscode/media/docs/`. Those images only load after `vscode/media/docs/` is on the `main` branch.

## Contents

1. [Package the extension with vsce](#1-package-the-extension-with-vsce)
2. [Sign in to the Marketplace](#2-sign-in-to-the-marketplace)
3. [Create the publisher](#3-create-the-publisher)
4. [Upload the extension](#4-upload-the-extension)
5. [Update the extension later](#5-update-the-extension-later)
6. [Optional: publish from the command line](#6-optional-publish-from-the-command-line)
7. [Optional: Open VSX for Cursor and VSCodium](#7-optional-open-vsx-for-cursor-and-vscodium)
8. [Unpublish or remove](#8-unpublish-or-remove)
9. [Troubleshooting](#9-troubleshooting)

## 1. Package the extension with vsce

**Do:** in the extension project folder, build and package:

```powershell
npm ci
npm run check
npx vsce package --allow-missing-repository --no-dependencies --baseImagesUrl https://raw.githubusercontent.com/KrishnaDistributedcomputing/snipwell/main/vscode/
```

**Why each part:**

| Part | Why |
| --- | --- |
| `npm ci` | Installs the exact dependencies from the lock file. |
| `npm run check` | Type check, lint and unit tests. Package only when they pass. |
| `vsce package` | Builds the `.vsix` file that the Marketplace accepts. |
| `--allow-missing-repository` | `package.json` has no `repository` field, and vsce otherwise stops. |
| `--no-dependencies` | The extension is bundled into one file, so no `node_modules` go into the package. |
| `--baseImagesUrl .../main/vscode/` | README images are relative paths such as `media/docs/01-install.png`. This option turns them into full `https://raw.githubusercontent.com/KrishnaDistributedcomputing/snipwell/main/vscode/media/docs/...` addresses, so they show on the Marketplace page. |

**Why `publisher` in `package.json` must match the publisher ID.** The Marketplace identifies an extension as `<publisher>.<name>`. Here that is `krishna-venkataraman.snipwell`. The `publisher` field must be exactly the publisher **ID** (`krishna-venkataraman`), not the display name ("Krishna Venkataraman"). If it does not match a publisher you own, the upload is rejected. The ID cannot be changed after the publisher is created.

**See:** `snipwell-0.2.3.vsix` in the project folder (about 2.2 MB). Check it:

```powershell
Get-FileHash .\snipwell-0.2.3.vsix -Algorithm SHA256
```

The 0.2.3 package has SHA-256 `7e219d3b5baa3ce9ee0b38f360867e198f0610ac1922347a637e4d4109604305`. If you rebuild, the hash can change; record the new one.

**Before uploading:** push the docs to GitHub, then open one README image address in a browser, for example `https://raw.githubusercontent.com/KrishnaDistributedcomputing/snipwell/main/vscode/media/docs/01-install.png`, and check that the picture loads.

## 2. Sign in to the Marketplace

**Do:** open <https://marketplace.visualstudio.com/manage> and sign in with the Microsoft account that owns the publisher.

**Why:** only the publisher's owner can upload extensions to it.

**See:** the Microsoft sign-in page.

![Microsoft sign-in page](../vscode/media/publish/01-start.png)

*The Microsoft sign-in page for the Marketplace management site.*

## 3. Create the publisher

This step is already done. It is included so it can be repeated or checked.

**Do:**

1. On the management page, choose **Create publisher**.
2. Fill in **Name**: `Krishna Venkataraman`, and **ID**: `krishna-venkataraman`.
3. Optionally add a description (here: "Snipwell: screenshots your AI assistant can safely use."), a logo and links such as the source code repository.
4. Choose **Create**.

**Why:** every extension belongs to a publisher. The ID becomes part of the extension's address and must match `package.json`.

**See:** the empty publisher form, then the filled form, then the publisher page "It's lonely here!", which says no extension has been uploaded.

![Empty Create Publisher form](../vscode/media/publish/02-create-publisher-form.png)

*The Create Publisher form, before filling it in.*

![Create Publisher form filled in](../vscode/media/publish/03-create-publisher-filled.png)

*Name "Krishna Venkataraman", ID "krishna-venkataraman", and the Snipwell description and repository link.*

![Publisher page with no extensions](../vscode/media/publish/04-publisher-page.png)

*The publisher page before any upload.*

## 4. Upload the extension

**Do:**

1. On the publisher page, choose **+ New extension**, then **Visual Studio Code**.
2. In **Upload Visual Studio Code extension**, drag `snipwell-0.2.3.vsix` into the box, or click to choose it.
3. Choose **Upload**.
4. Wait for verification. It usually takes a few minutes. Refresh the page to see the status.

**Why:** the web upload needs no token. The Marketplace checks the package (publisher, images, names) before it lists the extension.

**See:** the upload dialog, then the extension in the list with a verifying status, and finally as published. Open the public page `https://marketplace.visualstudio.com/items?itemName=krishna-venkataraman.snipwell` and check that the README, screenshots and icon show.

![Upload Visual Studio Code extension dialog](../vscode/media/publish/05-upload-dialog.png)

*New extension > Visual Studio Code opens the upload dialog.*

## 5. Update the extension later

**Do:**

1. Increase `"version"` in `package.json` (for example 0.2.2 to 0.2.3) and add a CHANGELOG entry.
2. Run the checks and package again with the same command as in step 1.
3. On the publisher page, open the extension's **...** (More Actions) menu and choose **Update**.
4. Upload the new `.vsix` and wait for verification.

**Why:** the Marketplace does not accept a version that already exists. Each upload needs a higher version number.

**See:** the new version on the extension page. Users get the update through VS Code's normal extension updates.

## 6. Optional: publish from the command line

The web upload is enough. The command line is useful for automation.

**Do:**

1. In Azure DevOps, open **User settings > Personal access tokens > New Token**. Set **Organization** to **All accessible organizations**, choose **Custom defined** scopes, choose **Show all scopes**, and tick **Marketplace > Manage**.
2. Sign in to vsce for the publisher, and type the token when asked (it is not shown):

```powershell
npx vsce login krishna-venkataraman
```

3. Publish:

```powershell
npx vsce publish --no-dependencies --baseImagesUrl https://raw.githubusercontent.com/KrishnaDistributedcomputing/snipwell/main/vscode/
```

**Never put the token in a file, a script, a commit, a log or a chat message.** Type it only at the prompt, or keep it in the operating system's credential store. Revoke it when it is no longer needed.

**Note:** Microsoft's publishing documentation says that **global** Personal Access Tokens in Azure DevOps were retired on 1 December 2026, and recommends publishing without long-lived tokens, for example Trusted Publishing from GitHub Actions (`vsce publish --oidc`). Check that a token you create still works before relying on this route; otherwise use the web upload in step 4.

## 7. Optional: Open VSX for Cursor and VSCodium

Cursor, VSCodium and some other editors install extensions from the Open VSX Registry instead of the Visual Studio Marketplace.

**Do:**

1. Create an Eclipse account and sign in to <https://open-vsx.org> with GitHub.
2. Sign the Publisher Agreement, and create the namespace `krishna-venkataraman`. If the extension is already on the Visual Studio Marketplace, Open VSX requires you to own the matching namespace.
3. Create an access token on the Open VSX Access Tokens page.
4. Publish the packaged file:

```powershell
npx ovsx publish snipwell-0.2.3.vsix -p <token>
```

The same token rules apply: never put it in files or chat.

## 8. Unpublish or remove

On the publisher page, open the extension's **...** (More Actions) menu.

| Action | Effect |
| --- | --- |
| **Unpublish** | The extension can no longer be downloaded from the Marketplace or VS Code. Its statistics are kept. Use this to take it down temporarily. |
| **Remove** | Deletes the extension permanently. Statistics are removed, and the extension name is reserved and cannot be used again. This cannot be undone. |
| **Delete this version** | In the extension's reports, on the Manage tab. Removes one older version. A deleted version number cannot be reused, and the latest version cannot be deleted. |

Prefer unpublishing over removing.

## 9. Troubleshooting

| Problem | Cause | What to do |
| --- | --- | --- |
| The upload is rejected because of the publisher, or "publisher not found" | `publisher` in `package.json` does not match the publisher ID exactly, or you are signed in with a different account | Check that `package.json` has `"publisher": "krishna-venkataraman"` (the ID, lower case, with the hyphen). Sign in with the account that owns the publisher. Package again. |
| Image or SVG errors | vsce refuses SVG icons and SVG images (except trusted badge providers), and README and CHANGELOG image addresses must be `https` | Use PNG images, as Snipwell does (`media/icon.png`). Use `--baseImagesUrl` with an `https` address. |
| Images are broken on the Marketplace page | The docs are not pushed yet, or the path is wrong | Push `vscode/media/docs/` to `main`, then open the raw image address in a browser. |
| "already exists" for the version | This version number was already uploaded | Increase the version in `package.json`, package again and upload. |
| "The extension 'name' already exists in the Marketplace" | Another publisher already uses the extension name or display name | Choose a different name. |
| More than 30 tags | Too many `keywords` in `package.json` | Use at most 30 keywords. |
| 401 or 403 from the command line | The token has the wrong scope or organisation | Use **All accessible organizations** and the **Marketplace > Manage** scope, and check the note about retired global tokens in step 6. |

## Related

- [Extension README](../vscode/README.md)
- [Extension release assets](../vscode/RELEASE-ASSETS.md)
- [New developer guide](NEW-DEVELOPER-GUIDE.md)
- [VS Code and Visual Studio security](VSCODE-SECURITY.md)
- Microsoft: [Publishing Extensions](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)
