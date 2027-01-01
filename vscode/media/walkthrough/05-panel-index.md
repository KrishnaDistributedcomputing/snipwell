# Browse spec images and generate the figure index

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

Part of Snipwell for VS Code 0.2.3, which works with the Snipwell Windows app 1.3 or newer (current release 1.3.18).

- Open the **Snipwell** icon in the Activity Bar. The **Spec images** panel groups images **by tag** or **by requirement**. Use the filter button to search, and click an image to preview it.
- Right-click an image to edit its metadata, rename its id (references in markdown are updated after you confirm) or delete it (moved to the Recycle Bin after you confirm).
- Run **Snipwell: Generate figure index**. It writes or updates a table of all spec images (id, title, tags, requirement, used-in files) in `specs/figures.md`.

This step is ticked when the figure index has been generated.

[Generate figure index](command:snipwell.spec.generateIndex)

![Spec images panel](../docs/05-panel.png)

*The Spec images panel, grouped by tag.*

![Figure index](../docs/09-figure-index.png)

*The generated figure index.*
