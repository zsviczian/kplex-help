---
aliases:
  - K-Plex 0.4.6 release notes
tags:
  - kplex-help/release-notes
Note type: ReleaseNotes
Guide:
  - "[[Releases 0.4]]"
Previous:
  - "[[Release 0.4.5]]"
Next:
  - "[[Release 0.5.0]]"
Explains:
  - "[[Create a relationship]]"
  - "[[Create notes and placeholders]]"
  - "[[Connection details and evidence]]"
  - "[[Unlink and delete]]"
  - "[[Drag drop and reclassify]]"
  - "[[Images in nodes]]"
  - "[[How indexing works]]"
  - "[[Mobile and touch]]"
  - "[[Use K-Plex through Obsidian CLI]]"
Related:
  - "[[Screenshot - Relationship creation properties.png]]"
  - "[[Screenshot - Local video thumbnail.png]]"
  - https://github.com/zsviczian/kplex/releases
  - https://github.com/zsviczian/kplex/pull/323
  - https://github.com/zsviczian/kplex/pull/324
  - https://github.com/zsviczian/kplex/pull/325
  - https://github.com/zsviczian/kplex/pull/326
  - https://github.com/zsviczian/kplex/pull/327
  - https://github.com/zsviczian/kplex/pull/328
  - https://github.com/zsviczian/kplex/pull/332
kplex-id: a6c9b978-ec0c-4cde-845e-54fa66442ff0
---
# K-Plex 0.4.6 — Shape notes and connections as you work

K-Plex 0.4.6 is available. Choose a note type and fill in properties while you create a note, change the meaning of a connection from the canvas, and recognize video attachments by their thumbnails. Folder changes and imports also leave you freer to keep working on the part of the map you are using.

released on:: [[2026-11-24]]

Published November 24, 2026.

## Create the note you meant to make

In **Add relationship**, choose a file type, pick a **Note type** and fill in its properties before saving. The **Action** menu sits below the file type and template controls. You can give a note a display name that differs from its filename, and untouched template properties keep their values. See [[Create notes and placeholders]].

![[Screenshot - Relationship creation properties.png]]

*Desktop. Pick a template, fill in a property, and choose what Action does after saving.*

Find attachments such as images, PDFs and drawings in the relationship search when the Markdown source can own the link. The composer also accepts complete Markdown web links and wikilinks and preserves their display labels. A notice tells you when a saved connection is hidden by the current filters or lenses. The general **Add relationship** command remembers the last role and field you saved and uses the invoking canvas to choose the source. See [[Create a relationship]].

## Inspect and change a connection

Right-click a connector to **Change ontology** when a single editable document property or a matching reciprocal pair defines it. The dialog starts in the current direction and offers all six directions. For an inferred connection, choose **Define relationship** to add a property while keeping the original link. This also works when an inferred body link was already shown as a Parent.

**Connection details** groups add, change, visibility and style actions above the evidence. Ontology defined in the Markdown body is edited in the source note. With **Hide connection**, the form also handles the initial Hidden property setup. See [[Connection details and evidence]].

## Recognize a video in the graph

Visible local video attachments can show a still frame. **Generate thumbnails for local videos** is on by default under **Node images**. Large frames and unsupported videos show their attachment icon. Visible YouTube link nodes can also show previews when **Allow remote node images** is enabled. See [[Images in nodes]].

![[Screenshot - Local video thumbnail.png]]

## Organize folders and keep exploring

Import a folder with its nested contents, including empty subfolders. K-Plex skips `.DS_Store` files and can retry a partial import without copying everything again. Right-click a folder in the graph to rename or delete it. Folder deletion has its own confirmation preference, and deleting a file or folder removes its entries from Past nodes and fixed pins. The move confirmation and **Remaining references** report can be turned off separately. See [[Drag drop and reclassify]] and [[Unlink and delete]].

During saved-graph startup, K-Plex queues wider checks caused by folder changes until the saved graph is loaded and prioritizes edits affecting the visible canvas. Index diagnostics provide more detail for troubleshooting. Copy-only imports keep moving, and Obsidian and the note’s template determine how a new note first opens. See [[How indexing works]].

## Tune navigation and use the CLI skill

**Pinch zoom sensitivity** adjusts trackpad and touchscreen pinching. The default is **5**, and saved values are preserved. Property labels and icons also fit more consistently in Compass, Mind Map and Facets. Fresh vaults use lowercase default relationship field names. See [[Mobile and touch]].

Install the K-Plex Obsidian CLI skill from the source repository to give a local assistant a guide to inspecting your map. See [[Use K-Plex through Obsidian CLI]].

## Change history

Browse [K-Plex releases](https://github.com/zsviczian/kplex/releases). The changes are also described in [#323](https://github.com/zsviczian/kplex/pull/323), [#324](https://github.com/zsviczian/kplex/pull/324), [#325](https://github.com/zsviczian/kplex/pull/325), [#326](https://github.com/zsviczian/kplex/pull/326), [#327](https://github.com/zsviczian/kplex/pull/327), [#328](https://github.com/zsviczian/kplex/pull/328) and [#332](https://github.com/zsviczian/kplex/pull/332).
