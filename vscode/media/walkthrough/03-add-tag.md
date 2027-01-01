# Add a capture to the spec and tag it

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

Captures come from the Snipwell Windows app (current release 1.3.19) or from any image file.

1. Run **Snipwell: Add capture to spec** (Command Palette, Ctrl+Shift+P).
2. Choose **Recent Snipwell capture**, **Image file...** or **Clipboard image**.
3. Enter a stable **id** (a slug such as `login-error`), a **title**, **tags** (comma-separated), a **feature or requirement ID** such as `REQ-12`, and **notes**.
4. The image is copied into the assets folder as `<id>.png`, with a metadata file `<id>.png.snip.json` next to it.

This step is ticked when the command has been run.

[Add capture to spec](command:snipwell.spec.addCapture)

![Choosing the image](../docs/03-add-capture.png)

*Choose a recent Snipwell capture or an image file.*

![Entering the id](../docs/04-tag-metadata.png)

*Enter the stable id, then title, tags, requirement and notes.*
