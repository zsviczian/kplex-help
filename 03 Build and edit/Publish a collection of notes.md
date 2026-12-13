---
aliases:
  - "K-Plex Publish"
  - "Publish an Obsidian vault"
tags:
  - "kplex-help/how-to"
  - "kplex/publish"
Guide:
  - "[[Export and share a canvas]]"
Explains:
  - "[[Repair cafe field guide]]"
  - "[[K-Plex Web]]"
Friend:
  - "[[Excalidraw integration]]"
  - "[[Exploration Canvas]]"
kplex-id: 77b6b367-6cce-4b1a-b3c3-d4f0491f07bb
---
# Publish a collection of notes

Share the route through your notes as well as the notes themselves. A K-Plex publication gives readers a graph they can explore in Compass, Mind Map, or a selected Exploration Canvas, with a Sidecar for reading and optional full-text search.

## Open Publish

**From K-Plex on desktop.** Right-click an empty part of the canvas and choose **Export → Publish static site**.

![[Screenshot - Publish canvas menu.png]]

**From Obsidian’s command palette.** Press **Ctrl+P** on Windows or Linux, or **Cmd+P** on macOS. Search for **K-Plex: Publish static site** and press **Enter**.

![[Screenshot - Publish command palette.png]]

Both routes open the same setup, where you choose an entry note and what to share.

## Try it with the repair café

1. **Choose what to publish.** Set [[Repair cafe field guide]] as the entry note, include the **Publish demo** folder, and exclude [[Repair cafe organizer notes]].
2. **Choose what readers can see.** Turn on **Review linked attachments**. To make **Workshop role** values searchable, add that field to **Public properties**. Then choose **Preview publication**.
3. **Publication review.** Check that the organizer note is outside the selection. Approve **Icon - Stopwatch.svg** to include it in the arrival excerpt. Leave **Include Markdown backs of drawings** unchecked for the first export.
4. **Set up the reader.** In **Reader defaults**, choose how the graph and Sidecar open. If you export both color modes, you can start in light, dark, or the reader’s system theme. Settings in a shared link take priority.
5. **Export publication.** Under **Save files in**, choose **Create a subfolder** or **Use selected folder**. To set the exact folder name, create or select that folder in the picker and use it directly. Choose **Export site** for static hosting. For an offline copy, choose **Download web runtime** or select a runtime pack before exporting.

Use **Back** and **Continue** to revisit your choices. Changing the selection or shared content calls for a fresh review. After exporting, compare the repair café’s four drawing pages with the live embeds in the field guide. For a second export, approve the Markdown back of [[Repair cafe arrival map]] and compare its own page again.

## Share a saved Exploration Canvas

1. In **Choose what readers can see**, find **Exploration canvases** and choose **Add canvas** to select a saved map.
2. Select the vault notes and web link nodes that readers should be able to open. Only visible cards from the selected content appear.
3. Check the canvas in **Publication review**. If it has text cards, turn on **Include canvas-only notes** to share their Markdown and visible connections. Attachments embedded in these cards stay out of the web copy.
4. In **Set up the reader**, turn on **Include pins** to carry over pins for selected canvases and notes.
5. In **Export publication**, download or choose a compatible [[K-Plex Web runtime package]]. Open the export and check the canvas in the browser before sharing it.

## Choose an output

| Format | Open it this way |
| --- | --- |
| **Export site** | Serve the whole folder over HTTP, or upload its contents to a static host such as GitHub Pages. |
| **Export offline folder** | Open the folder’s index.html directly in a browser. Keep the accompanying files together. |
| **Export offline HTML** | Open the exported HTML file directly in a browser. The publication travels in one file. |

After a site export, **Open site in browser** starts a preview at an address beginning with `http://127.0.0.1:`. K-Plex serves the exported files from desktop Obsidian for your own computer. To share the site, upload the exported folder to a static host. **Show export folder** reveals `index.html` in Explorer or Finder.

## Review what becomes public

Anyone with the exported files can read the selected material. Check the note list, approved attachments, public properties, and drawing backs each time you share a new copy. YouTube embeds become clickable links. To show a remote image directly, save it in the vault and approve the local attachment.

If Preview proposes note IDs, review them and choose **Apply these note IDs** before previewing again. If a drawing needs attention, follow the reason beside its name. For an open drawing, save and close it before refreshing Preview.

## Continue with your notes

Pick a small collection with a clear entry point. Open the exported copy yourself and follow the paths a reader will take before sharing it.
