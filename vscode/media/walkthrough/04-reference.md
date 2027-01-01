# Reference the image in spec.md

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

Part of Snipwell for VS Code 0.2.3, which works with the Snipwell Windows app 1.3 or newer (current release 1.3.18).

1. Open your spec, for example `specs/login-flow.md`.
2. Type `snip:` and pick an id from the list. The extension inserts a standard markdown image:
   `![Login error](assets/login-error.png "snip:login-error")`
3. You can also right-click an image in the **Spec images** panel and choose **Insert spec image reference**.

Hover over a reference to see the thumbnail and metadata. Press Ctrl+Click (Go to Definition) to open the image. References to unknown ids are flagged.

![Completion after snip:](../docs/06-completion.png)

*Typing snip: lists the ids.*

![Hover thumbnail](../docs/07b-hover-thumbnail.png)

*Hovering over a reference shows the thumbnail and metadata.*

![Unknown id warning](../docs/08-diagnostics.png)

*Unknown ids are flagged.*
