---
aliases:
  - "K-Plex 0.5.0 release notes"
tags:
  - "kplex-help/release-notes"
Note type: ReleaseNotes
Previous:
  - "[[Release 0.4.6]]"
Explains:
  - "[[Exploration Canvas]]"
  - "[[Publish a collection of notes]]"
  - "[[K-Plex Web]]"
  - "[[Repair cafe field guide]]"
  - "[[Use K-Plex through Obsidian CLI]]"
Friend:
  - "[[Release notes]]"
  - "[[K-Plex Web runtime package]]"
Related:
  - "[[Screenshot - Exploration Canvas research notebook.png]]"
  - "[[Screenshot - Published Exploration Canvas.png]]"
  - https://github.com/zsviczian/kplex/pull/337
  - https://github.com/zsviczian/kplex/pull/345
  - https://github.com/zsviczian/kplex/pull/347
  - https://github.com/zsviczian/kplex/pull/348
  - https://github.com/zsviczian/kplex/pull/349
  - https://github.com/zsviczian/kplex-web/pull/3
  - https://github.com/zsviczian/kplex/pull/353
  - https://cdn.jsdelivr.net/npm/@zsviczian/kplex-web@0.0.8/runtime-pack.json
kplex-id: 1028203f-b657-4006-aba3-5d999852499e
---
# K-Plex 0.5.0 — Save and share a map people can explore

Gather connected notes into a map you can arrange, save, and reopen. When it’s ready to share, publish the map and the notes you choose as a site or an offline HTML file. Readers can follow your connections, read notes beside the graph, and search the material you shared.

## Keep an exploration in your vault

Start an [[Exploration Canvas]] from a note. Expand the branches you need, drag cards into position, and add canvas-only Markdown notes for commentary that belongs with the map. Selecting a different card brings it into focus while the arrangement stays in place. Drag one card, hold **Shift** to take its direct neighbors with it, or add **Ctrl** (**Command** on Mac) to reach neighbors two connections away.

![[Screenshot - Exploration Canvas research notebook.png|940]]

*A research notebook with connected notes arranged in the desktop view. The highlighted note is in focus.*

The first save asks where to store the map. After you name it, K-Plex autosaves to a standard Obsidian `.canvas` file in that vault folder. The file stores card positions, sizes, canvas-only notes, and on-canvas connections. Regular note cards still refer to the original files. You can pin the canvas, reopen it from History, or edit the same file in Obsidian Canvas. K-Plex offers to lock its edits when the file is open in both editors.

Use the **…** menu on a canvas-only note to convert it to a Markdown file. During conversion, choose which eligible canvas connections become YAML relationships. Future maps can then use those connections through your vault’s ontology.

## Publish a collection in five steps

On desktop, right-click an empty part of the K-Plex canvas and choose **Export → Publish static site**, or run **K-Plex: Publish static site** from Obsidian’s command palette. The screenshots use the [[Repair cafe field guide]] example. Use **Back** to revisit a step. Changing what you share calls for a fresh review. See [[Publish a collection of notes#Open Publish|how to open Publish]].

### 1. Choose what to publish

Name the publication and pick the entry note. Include all vault notes or choose notes through folder, tag, note, and property rules. Exclusions take priority.

![[Screenshot - Publish step 1 - Select notes.png|620]]

### 2. Choose what readers can see

Decide which properties, attachments, and web link nodes can be shared. **Use configured display names** follows the priority order from K-Plex in Obsidian. **Public properties** makes selected values searchable and readable in the export data. Visible relationship labels are included separately.

Under **Exploration canvases**, use **Add canvas** to choose named maps. The reader shows the visible cards whose notes or web links are included in the publication.

![[Screenshot - Publish step 2 - Choose shared content.png|620]]

### 3. Review the publication

Select **Preview publication** to check the notes, connections, and references. Approve the attachments and drawing backs you want to share, and review any proposed note IDs before applying them.

When a selected canvas contains text cards, **Include canvas-only notes** lets you share their formatted text and visible connections. Check the text on those cards before exporting.

![[Screenshot - Publish step 3 - Review publication.png|620]]

### 4. Set up the reader

Choose the initial view, Sidecar position and visibility, theme, siblings, crosslinks, and relationship labels. Include pins if you want readers to have starting points at the top. Light and dark themes are available by default. A copied note address can specify different reader settings.

![[Screenshot - Publish step 4 - Set up the reader.png|620]]

### 5. Export publication

For site and offline folder exports, choose **Create a subfolder** to let K-Plex name the export. For an exact name, choose **Use selected folder** and create or select that folder in the picker. If the folder has contents, you can keep unrelated files, confirm replacement of the folder's contents, or choose a different folder.

![[Screenshot - Publish step 5 - Export publication.png|620]]

**Export site** creates a folder for a static host such as GitHub Pages. Sites with Exploration Canvas include their compatible reader files. Other sites can load the reader from jsDelivr. **Open site in browser** starts a local preview at an address beginning with `http://127.0.0.1:`. K-Plex serves the exported files from desktop Obsidian to a browser on the same computer. The preview ends when K-Plex unloads or you open another site preview. Upload the export folder to share the site with others. **Show export folder** reveals `index.html` in Explorer or Finder.

**Export offline folder** keeps notes and assets in separate files. **Export offline HTML** opens Save As for one self-contained HTML file and asks for confirmation if that file already exists. Both formats open directly in a browser. Use the buttons below the export controls to open the result or reveal its folder.

## Explore the published graph

Readers can switch between Compass and Mind Map, open any included Exploration Canvas, resize the Sidecar, and revisit notes from their session history. **Include pins** carries over pins for notes and canvases in the publication. On a published canvas, readers can move cards, show connected public notes, hide cards, and reset the map to its published arrangement. These edits are temporary.

![[Screenshot - Published Exploration Canvas.png|940]]

*The same browser reader works with offline HTML. The published canvas pin appears at the top, and a canvas-only note is unfolded on the map.*

Turn on **Include web link nodes** to publish website nodes and their graph connections, including site nodes that group related links. The Sidecar previews pages that allow embedding and offers an original-page link. Supported public GitHub links show a summary in the Sidecar.

## Give a drawing the right place on the page

Share Excalidraw drawings as SVG with embedded fonts or as PNG at a chosen resolution. Export light drawings, dark drawings, or both independently of the reader theme. When both image variants are included, the reader switches between them with the theme.

`excalidraw-open-md` determines which side opens on the drawing’s own page. You can also approve Markdown backs for drawings that open on the canvas. `excalidraw-embed-md` controls ordinary embeds in other notes. Explicit image references can show the drawing, a frame, or an area, while references to a Markdown heading or block show that excerpt. Open the [[Repair cafe field guide]] to compare all four combinations and see the same drawing used in different ways.

## Open the same node again from a link

Right-click a node and choose **Copy path → As K-Plex URL** to copy a link that centers it in K-Plex. A note with a unique `kplex-id` keeps its link when renamed or moved. Other files and folders use their vault-relative paths, and tags use their full names. The submenu also offers the standard Obsidian URL for files, available paths for files and folders, and the original **Copy node link** action.

## Configure a vault through Obsidian CLI

A script or local assistant can set up relationship fields and inverse pairs, style note types and connectors, and manage palettes, lenses, pins and supported display settings. Review the proposed changes before applying them, then check what was saved. You can also export settings to use in another vault or review a rollback. If a node or connector looks different from what you configured, inspect which styles and lenses shaped what you see.

Open the cog menu on the K-Plex canvas and choose **Copy K-Plex skill**. Paste the instructions into your assistant so it knows which skill to read and how to connect to the intended vault. The new configuration and style inspection methods require K-Plex 0.5.0 or later. See [[Use K-Plex through Obsidian CLI]].

## Open publications with K-Plex Web

[[K-Plex Web]] is the standalone reader behind sites and offline files. Its own repository hosts the reader’s source and issue tracker. The [[K-Plex Web runtime package]] is distributed on npm as `@zsviczian/kplex-web`. To bundle or export offline, use **Download web runtime** in Publish or select a compatible runtime pack JSON file.

For Exploration Canvas, save the 0.0.8 runtime pack and select the JSON file in **Export publication**. This pack supports canvas pins and canvas-only notes. [Download the K-Plex Web 0.0.8 runtime pack](https://cdn.jsdelivr.net/npm/@zsviczian/kplex-web@0.0.8/runtime-pack.json)

## Workspace and reliability

K-Plex hides Obsidian’s bottom status bar while a K-Plex view is active, so the canvas and History can use that space. Work on indexing and saved snapshots reduces repeated work when restoring a saved graph and helps keep the displayed context available as indexing catches up. See [[How indexing works]].

## Sources

- [K-Plex Publish implementation](https://github.com/zsviczian/kplex/pull/337)
- [Sidecar, navigation, and Offline HTML improvements](https://github.com/zsviczian/kplex/pull/345)
- [Separate browser reader and shared code](https://github.com/zsviczian/kplex/pull/347)
- [Vault configuration API and CLI skill](https://github.com/zsviczian/kplex/pull/348)
- [Exploration Canvas](https://github.com/zsviczian/kplex/pull/349)
- [Exploration Canvas in K-Plex Web](https://github.com/zsviczian/kplex-web/pull/3)
- [Indexing and saved snapshot work](https://github.com/zsviczian/kplex/pull/353)
