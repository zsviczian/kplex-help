---
aliases:
  - Save a K-Plex exploration
  - Canvas-only notes
tags:
  - kplex-help/how-to
  - kplex/canvas
Guide:
  - "[[Canvas views]]"
Friend:
  - "[[Past nodes and pins]]"
  - "[[Publish a collection of notes]]"
  - "[[Create a relationship]]"
Related:
  - https://jsoncanvas.org/spec/1.0/
  - "[[Screenshot - Exploration Canvas research notebook.png]]"
  - "[[Screenshot - Exploration Canvas editing lock.png]]"
kplex-id: 3229eb09-218f-465f-b445-95e52319e97d
---
# Build an Exploration Canvas

Keep the notes you discover while working on a question, arrange them by hand, and pick up where you left off. Exploration Canvas keeps the map in place as you follow a different note.

Open the demo **Workshop planning map** from Pins to try a saved example. It brings the workshop plan, materials and review together. The **Workshop sketch** card holds a checklist that lives inside the canvas. In Compass or Mind Map, right-click its node and choose **Open as Exploration Canvas**.

## Gather and arrange notes

1. Start from a note such as [[Example - Research question]]. Open **Views and lenses → Canvas view → Exploration Canvas**.
2. Select **+** on a card to add connected notes. Click one to put it in focus. Double-click to open its document. To start over, choose **New Exploration Canvas** explicitly.
3. Drag a card to move it. **Shift-drag** also moves directly connected cards. **Ctrl+Shift-drag**, or **Command+Shift-drag** on Mac, reaches cards two connections away. **Keep card fixed** anchors the card and stops movement through it.
4. Open the canvas menu beside its name and choose **Save canvas as**. The first save asks which vault folder to use. Named canvases autosave by default. Choose **Pin this canvas** to return to the same map from Pins, or reopen it from History.

![[Screenshot - Exploration Canvas research notebook.png|940]]

*A research notebook arranged in Exploration Canvas on desktop. The glowing card is in focus, and the plus buttons let you explore further.*

## Write something that belongs on the map

Choose **Add canvas-only note** in the canvas menu. Click the card to write in Obsidian’s Markdown editor, then choose **Done** to read the rendered note. Resize it from any edge, fold it to its first line, or drag one of its four gates to connect it to another card. The text and its connections live inside this canvas file.

Use the card’s **…** menu to **Convert to Markdown file** when the note should stand on its own. Choose a filename, folder, and optional note type. For each connection to another Markdown file, choose a property to write into the new note’s YAML or keep the connection on the canvas. A connection to another canvas-only note stays in the canvas file until that note is converted too.

For regular vault notes, dragging a relationship gate opens the usual [[Create a relationship|relationship workflow]]. **Connect cards on this canvas** keeps the connection specific to this map.

## Open the same file in Obsidian Canvas

Saving creates a standard JSON Canvas `.canvas` file in the vault. It holds the cards, their positions and sizes, the visible connectors, and the Markdown text of canvas-only notes. File-backed cards still point to the original files. K-Plex adds its own metadata for details such as folded branches and anchors.

Choose **Open in Obsidian Canvas** from the canvas menu. To return to K-Plex, right-click the file in Obsidian and choose **Open as Exploration Canvas**. Both views work with the same saved file. When both tabs are open, choose **Lock K-Plex editing** to avoid races between the two editors. You can still navigate the map while it is locked. Close the native Canvas tab to resume editing.

![[Screenshot - Exploration Canvas editing lock.png|640]]

*When the same file is open in Obsidian Canvas, K-Plex offers to lock editing and can remember your choice.*

When you want others to explore your map, choose it as the entry in [[Publish a collection of notes|Publish static site]], or add it as a canvas readers can open later. Review the public notes, links, and canvas-only text before exporting.
