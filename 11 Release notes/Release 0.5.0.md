---
aliases:
  - "K-Plex 0.5.0 release notes"
tags:
  - "kplex-help/release-notes"
  - "kplex/unreleased"
Note type: ReleaseNotes
Previous:
  - "[[Release 0.4.6]]"
Explains:
  - "[[Publish a collection of notes]]"
  - "[[Repair cafe field guide]]"
Friend:
  - "[[Release notes]]"
kplex-id: 1028203f-b657-4006-aba3-5d999852499e
---
# K-Plex 0.5.0 — Share a map people can explore

Turn an Obsidian collection into a map anyone with a browser can explore. Readers can follow your connections, read notes beside the graph, and search the material you chose to share. Start with [[Publish a collection of notes]].

> [!note] Draft for 0.5.0

## Publish a collection in five steps

On desktop, right-click an empty part of the K-Plex canvas and choose **Export → Publish static site**, or run **K-Plex: Publish static site** from Obsidian’s command palette. The screenshots use the [[Repair cafe field guide]] example. Use **Back** to revisit a step. Changing what you share calls for a fresh review. See [[Publish a collection of notes#Open Publish|how to open Publish]].

### 1. Choose what to publish

Name the publication and pick the entry note. Include all vault notes or choose notes through folder, tag, note, and property rules. Exclusions take priority.

![[Screenshot - Publish step 1 - Select notes.png|620]]

### 2. Choose what readers can see

Decide which properties, attachments, and web link nodes can be shared. **Use configured display names** follows the priority order from K-Plex in Obsidian. **Public properties** makes selected values searchable and readable in the export data. Visible relationship labels are included separately.

![[Screenshot - Publish step 2 - Choose shared content.png|620]]

### 3. Review the publication

Select **Preview publication** to check the notes, connections, and references. Approve the attachments and drawing backs you want to share, and review any proposed note IDs before applying them.

![[Screenshot - Publish step 3 - Review publication.png|620]]

### 4. Set up the reader

Choose the initial view, Sidecar position and visibility, theme, siblings, crosslinks, and relationship labels. Include pins if you want readers to have starting points at the top. Light and dark themes are available by default. A copied note address can specify different reader settings.

![[Screenshot - Publish step 4 - Set up the reader.png|620]]

### 5. Export publication

For site and offline folder exports, choose **Create a subfolder** to let K-Plex name the export. For an exact name, choose **Use selected folder** and create or select that folder in the picker. If the folder has contents, you can keep unrelated files, confirm replacement of the folder's contents, or choose a different folder.

![[Screenshot - Publish step 5 - Export publication.png|620]]

**Export site** creates a folder for a static host such as GitHub Pages and can use the web reader from jsDelivr. **Open site in browser** starts a local preview at an address beginning with `http://127.0.0.1:`. K-Plex serves the exported files from desktop Obsidian to a browser on the same computer. The preview ends when K-Plex unloads or you open another site preview. Upload the export folder to share the site with others. **Show export folder** reveals `index.html` in Explorer or Finder.

**Export offline folder** keeps notes and assets in separate files. **Export offline HTML** opens Save As for one self-contained HTML file and asks for confirmation if that file already exists. Both formats open directly in a browser. Use the buttons below the export controls to open the result or reveal its folder.

## Explore the published graph

Readers can switch between Compass and Mind Map, resize the Sidecar, and revisit notes from their session history. Pins and history use the graph’s note-type colors and icons.

Turn on **Include web link nodes** to publish website nodes and their graph connections, including site nodes that group related links. The Sidecar previews pages that allow embedding and offers an original-page link. Supported public GitHub links show a summary in the Sidecar.

## Give a drawing the right place on the page

Share Excalidraw drawings as SVG with embedded fonts or as PNG at a chosen resolution. Export light drawings, dark drawings, or both independently of the reader theme. When both image variants are included, the reader switches between them with the theme.

`excalidraw-open-md` determines which side opens on the drawing’s own page. You can also approve Markdown backs for drawings that open on the canvas. `excalidraw-embed-md` controls ordinary embeds in other notes. Explicit image references can show the drawing, a frame, or an area, while references to a Markdown heading or block show that excerpt. Open the [[Repair cafe field guide]] to compare all four combinations and see the same drawing used in different ways.

## Open the same node again from a link

Right-click a node and choose **Copy path → As K-Plex URL** to copy a link that centers it in K-Plex. A note with a unique `kplex-id` keeps its link when renamed or moved. Other files and folders use their vault-relative paths, and tags use their full names. The submenu also offers the standard Obsidian URL for files, available paths for files and folders, and the original **Copy node link** action.

## Sources

- [K-Plex Publish implementation](https://github.com/zsviczian/kplex/pull/337)
- [Sidecar, navigation, and Offline HTML improvements](https://github.com/zsviczian/kplex/pull/345)
