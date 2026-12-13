---
aliases:
  - Drag drop and reclassify
  - Move files and assign tags from the graph
tags:
  - kplex-help/how-to
  - kplex/relationships
  - kplex/interaction
Friend:
  - "[[Past nodes and pins]]"
  - "[[Build a Map of Content]]"
  - "[[Garden your vault]]"
Previous:
  - "[[Create notes and placeholders]]"
Next:
  - "[[Connection details and evidence]]"
Related:
  - https://www.youtube.com/watch?v=oRUXDwe-x3Q
  - https://www.youtube.com/watch?v=O-7JHDj5d7Y
kplex-id: 886775b5-094c-4a2f-bde2-893a3494b7de
---
# Drag drop and reclassify

Connect notes, bring material into a project or move a file into a folder. Drag the item to its destination and review the change before applying it.

![[Screenshot - Two independent Plexes.png]]

*Two adjacent canvases keep different centers. Keep a destination in one while exploring possible sources in the other.*

## Try it

Drag a file from Obsidian's file explorer onto the central node to navigate to it, or into a Parent, Friend, Challenger or Child area to open the linking dialog with that role selected. Drag an existing direct neighbor to another relationship area to reclassify it. Drag a gate to a pin or Past nodes entry to create that gate's relationship.

Valid drop areas light up. After reclassifying a connection with several sources, inspect [[Connection details and evidence|Connection details]] rather than assuming every source has changed.

## Bring notes into and out of the canvas

Resolved note links from **Bases** use the same center/relationship-area destinations as file-explorer notes. Dropping a sibling into a relationship area adds a direct relationship to the center without removing its shared parent or other relationships.

Drag a note, attachment, URL or placeholder **node body** into a Markdown editor to insert its link. Tags insert `#tag` text. Drag supported nodes into another canvas to navigate or start a relationship there. Gates retain their connection gestures.

Use the toolbar **+** or **New K-Plex tab** to open an adjacent canvas. Its central editor/normal-node choice and Markdown mode belong to that view. Each canvas can follow its own document tab; see [[Note-tab synchronization]].

## Move files into folders

Drag a file or folder's **gate** onto a folder to move it there. With a folder in the center, you can also drag its gate onto a file or attachment to bring that item into the folder.

Review the source and destination in the confirmation. Holding **Alt** on Windows or **Option** on macOS skips it for that move. Use the dialog's preference to skip future drag-and-drop move confirmations. Collision and folder-ancestry checks still apply. Obsidian updates links according to its file settings.

For a deliberate move without a drag, right-click a real file or folder node and choose **Move…**, then select the destination. A folder's Child gate dragged into empty space instead offers **Create note** and **Create subfolder** inside that folder. Folder membership is physical location: it does not offer an Unlink or Hidden action that would pretend to remove the relationship without moving the file.

## Assign a tag or Note Type

Drag a Markdown note onto a tag in history or pins to add it to the note's `tags` property. A tag's gate can also be dropped onto a Markdown note in the canvas, history or pins. A tag from another canvas can be dropped into a note's Parents area.

Where offered, choose **Tag** or **Note Type**. A Note Type keeps the tag in the YAML `tags` list and also uses the configured Style property. A note has one Note Type; replacing an existing type requires an explicit choice, with the other remaining an ordinary tag.

Tag connector menus can change between ordinary Tag and Note Type. Editable YAML membership can be removed; inline tag evidence remains inspectable rather than being silently rewritten. Note Type links are twice the ordinary tag-link width by default and have a separate styling control.

## Import material from your computer

On desktop, drag external files or a folder from your system file explorer onto a supported Markdown note or folder in K-Plex. A folder target imports into that real folder without adding note-to-note ontology. A Markdown target can also link the imported files to that note.

Review the import in one dialog:

1. Choose the destination **Folder** for the batch.
2. For a Markdown target, review the direction and ontology. Dropping at a Child gate supplies a default, but you can change it; the same choice applies to the batch.
3. Review filenames and **After saving**, then **Import**. A single file uses this dialog directly, without a separate configuration step.

Folder imports copy their nested files and empty subfolders within the limits reported by the dialog. K-Plex skips Finder's `.DS_Store` files and keeps the original files outside the vault. Progress shows folder creation, copying and linking. If a copy or link fails partway through, use the dialog's retry or recovery action to continue from the work already saved.

## Choose a lateral relationship while dragging

Friend/Previous and Challenger/Next share the lateral areas. K-Plex remembers which family you last committed. Hold **Alt/Option** for Previous/Next or **Ctrl/Cmd** for Friend/Challenger; the canvas hint shows the choices. Pins and Past nodes can be drag sources too: move outward to export their node link, or along the bar to scroll.
