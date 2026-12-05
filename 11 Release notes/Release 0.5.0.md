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

## Choose the part you want to share

On desktop, right-click an empty part of the K-Plex canvas and choose **Export → Publish static site**, or run **K-Plex: Publish static site** from Obsidian’s command palette. Pick an entry note and include all vault notes or build a selection with note, folder, tag, and property rules. Exclusions take priority. **Preview publication** lets you review the selected notes and their connections, choose attachments, and check references that need attention. Use **Back** to revisit your selection.

![[Screenshot - Publish canvas menu.png]]

*Desktop. Publish is in the canvas Export submenu. See [[Publish a collection of notes#Open Publish|how to find Publish in the command palette]].*

**Use configured display names** follows the same priority order as K-Plex in Obsidian, so a title or alias can replace the filename. **Public properties** adds the selected property values to the exported data and makes them searchable. Visible relationship labels are included separately.

## Give readers a site or a copy they can open locally

Use **Export site** for GitHub Pages or another static host. The site can load the web player from jsDelivr. **Export offline folder** keeps notes and assets in separate files, while **Export offline HTML** packages the publication in one file. Both offline formats open directly in a browser.

Readers can switch between Compass and Mind Map, resize the Sidecar or dock it on either side or below the graph, and revisit notes in their session history. Pins are optional, and both pins and history use the graph’s note-type colors and icons. Light and dark themes are included by default. From the canvas menu, readers can control siblings, crosslinks, and relationship labels. A copied note address carries these choices along with the view, Sidecar, and theme settings.

Turn on **Include web link nodes** to publish website nodes and their graph connections, including site nodes that group related links. The Sidecar previews pages that allow embedding and offers an original-page link. Supported public GitHub links show a summary in the Sidecar.

## Give a drawing the right place on the page

Share Excalidraw drawings as SVG with embedded fonts or as PNG at a chosen resolution. Export light drawings, dark drawings, or both independently of the reader theme. When both image variants are included, the reader switches between them with the theme.

`excalidraw-open-md` determines which side opens on the drawing’s own page. You can also approve Markdown backs for drawings that open on the canvas. `excalidraw-embed-md` controls ordinary embeds in other notes. Explicit image references can show the drawing, a frame, or an area, while references to a Markdown heading or block show that excerpt. Open the [[Repair cafe field guide]] to compare all four combinations and see the same drawing used in different ways.

## Open the same node again from a link

Right-click a node and choose **Copy path → As K-Plex URL** to copy a link that centers it in K-Plex. A note with a unique `kplex-id` keeps its link when renamed or moved. Other files and folders use their vault-relative paths, and tags use their full names. The submenu also offers the standard Obsidian URL for files, available paths for files and folders, and the original **Copy node link** action.

## Sources

- [K-Plex Publish implementation](https://github.com/zsviczian/kplex/pull/337)
