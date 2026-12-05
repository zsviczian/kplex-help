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
Friend:
  - "[[Excalidraw integration]]"
kplex-id: 77b6b367-6cce-4b1a-b3c3-d4f0491f07bb
---
# Publish a collection of notes

Share the route through your notes as well as the notes themselves. A K-Plex publication gives readers a graph they can explore in Compass or Mind Map, a Sidecar for reading, and optional full-text search in a browser.

## Open Publish

**From K-Plex on desktop.** Right-click an empty part of the canvas and choose **Export → Publish static site**.

![[Screenshot - Publish canvas menu.png]]

**From Obsidian’s command palette.** Press **Ctrl+P** on Windows or Linux, or **Cmd+P** on macOS. Search for **K-Plex: Publish static site** and press **Enter**.

![[Screenshot - Publish command palette.png]]

Both routes open the same setup, where you choose an entry note and what to share.

## Try it with the repair café

1. Set [[Repair cafe field guide]] as the entry note and add a folder include rule for **Publish demo**.
2. Add a note exclusion for [[Repair cafe organizer notes]]. Turn on **Review linked attachments**. To make the example’s **Workshop role** values searchable, add that field to **Public properties**.
3. Choose **Preview publication**. Check that the organizer note is outside the selection. Approve **Icon - Stopwatch.svg** to include it in the arrival excerpt. Leave **Include Markdown backs of drawings** unchecked for the first export.
4. In **Reader defaults**, choose how the publication opens. Set the graph view, Sidecar position and visibility, siblings, crosslinks, and relationship labels. If you export both color modes, you can start in light, dark, or the reader’s system theme. Settings in a shared link take priority.
5. Choose an export format. **Export site** can use the web player from jsDelivr. For an offline copy, choose **Download web runtime** or select a local runtime pack before you export.
6. Compare the repair café’s four drawing pages with the live embeds in its field guide. For a second export, approve the Markdown back of [[Repair cafe arrival map]] and compare its own page again.

## Choose an output

| Format | Open it this way |
| --- | --- |
| **Export site** | Serve the whole folder over HTTP, or upload its contents to a static host such as GitHub Pages. |
| **Export offline folder** | Open the folder’s index.html directly in a browser. Keep the accompanying files together. |
| **Export offline HTML** | Open the exported HTML file directly in a browser. The publication travels in one file. |

## Review what becomes public

Anyone with the exported files can read the selected material. Check the note list, approved attachments, public properties, and drawing backs each time you share a new copy. YouTube embeds become clickable links. To show a remote image directly, save it in the vault and approve the local attachment.

If Preview proposes note IDs, review them and choose **Apply these note IDs** before previewing again. If a drawing needs attention, follow the reason beside its name. For an open drawing, save and close it before refreshing Preview.

## Continue with your notes

Pick a small collection with a clear entry point. Open the exported copy yourself and follow the paths a reader will take before sharing it.
